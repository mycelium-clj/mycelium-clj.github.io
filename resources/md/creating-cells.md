# Creating Cells

Cells are the atomic units of Mycelium. Each cell is a pure function with explicit schema contracts.

## Cell Registration

### defcell (recommended)

Register cells via `cell/defcell`. The cell ID is specified once — no duplication:

```clojure
(ns my-app.cells.auth
  (:require [mycelium.cell :as cell]))

(cell/defcell :auth/parse-request
  {:doc    "Extracts the auth token from the HTTP request body. Returns the token on success, or an error describing why the token is missing."
   :input  [:map [:http-request [:map [:body map?]]]]
   :output [:per-transition
            {:success [:map [:auth-token :string]]
             :failure [:map [:error-type :keyword]
                            [:error-message :string]]}]}
  (fn [_resources data]
    (let [body (get-in data [:http-request :body])]
      (if-let [token (get body "auth-token")]
        {:auth-token token}
        {:error-type :missing-token
         :error-message "No auth token provided"}))))
```

### defmethod (low-level)

The raw multimethod approach requires specifying the ID twice:

```clojure
(defmethod cell/cell-spec :auth/parse-request [_]
  {:id       :auth/parse-request
   :doc      "Extracts the auth token from the HTTP request body. Returns the token on success, or an error describing why the token is missing."
   :handler  (fn [_resources data]
               (let [body (get-in data [:http-request :body])]
                 (if-let [token (get body "auth-token")]
                   {:auth-token token}
                   {:error-type :missing-token
                    :error-message "No auth token provided"})))
   :schema   {:input  [:map [:http-request [:map [:body map?]]]]
              :output [:per-transition
                       {:success [:map [:auth-token :string]]
                        :failure [:map [:error-type :keyword]
                                       [:error-message :string]]}]}
   :requires []})
```

## Cell Spec Fields

| Field | Required | Description |
|-------|----------|-------------|
| `:id` | yes | Keyword identifier, conventionally `namespace/name` (e.g. `:auth/parse-request`) |
| `:doc` | yes | Non-empty string describing the cell's purpose and semantics — helps LLMs understand how the cell should be used |
| `:handler` | yes | `(fn [resources data] -> data)` for sync, or `(fn [resources data callback error-callback])` for async |
| `:schema` | yes | Map with `:input` (Malli schema) and `:output` (single schema or `[:per-transition {...}]` map) |
| `:requires` | no | Vector of resource keys the handler needs (e.g. `[:db]`) |
| `:async?` | no | Set to `true` for async handlers |
| `:pure` | no | `true` declares a data-only transform; mutually exclusive with `:effects` |
| `:effects` | no | Non-empty collection of keywords naming effects, e.g. `[:net :db]` |

## Declaring Effects

Cells may declare `:pure true` for data-only transforms or `:effects [:net :db]` for side effects. The two are mutually exclusive, and effect names are arbitrary keywords. Undeclared cells remain valid, but are never treated as pure and are listed under `:mycelium/compile-warnings` in the `myc/pre-compile` result with type `:undeclared-effects`.

```clojure
(cell/defcell :order/total
  {:doc    "Sums line items"
   :input  [:map [:items [:vector map?]]]
   :output [:map [:total number?]]
   :pure   true}
  (fn [_ {:keys [items]}] {:total (reduce + (map :price items))}))

(cell/defcell :order/save
  {:doc      "Persists the order"
   :input    [:map [:total number?]]
   :output   [:map [:order-id uuid?]]
   :requires [:db]
   :effects  [:db]}
  (fn [{:keys [db]} data] {:order-id (save-order! db data)}))
```

Composed workflows are pure only when every child is pure; effectful children contribute the union of their effects, and an undeclared child keeps the wrapper undeclared. Cell briefs include an `Effects:` line, and `dev/workflow->dot` fills effectful cells and dashes undeclared ones.

## Handler Signature

**Sync** (default):
```clojure
(fn [resources data] -> data)
```
- `resources`: map of injected dependencies (db, http-client, etc.)
- `data`: accumulating data map — all keys from prior cells are present
- Returns: the data map with new keys assoc'd

**Async** (`:async? true`):
```clojure
(fn [resources data callback error-callback])
```
- `callback`: call with `(callback updated-data)` on success
- `error-callback`: call with `(error-callback exception)` on failure

## Output Schema Formats

**Single schema** — all transitions must satisfy it:
```clojure
:output [:map [:result :int]]
```

**Per-transition schemas** — each dispatch transition has its own contract. Wrap the map in `[:per-transition ...]`:
```clojure
:output [:per-transition
         {:found     [:map [:profile [:map [:name :string] [:email :string]]]]
          :not-found [:map [:error-type :keyword] [:error-message :string]]}]
```

The transition keys must match the dispatch labels defined in the workflow's `:dispatches` for this cell. A bare map (without the `[:per-transition ...]` wrapper) is always interpreted as lite-map syntax, never per-transition.

## Rules

1. Return only new/changed keys — key propagation (on by default) merges input automatically
2. Output must satisfy the declared `:output` schema for the matched transition
3. Never import or call other cells — cells are isolated by design
4. Use only resources passed via the first argument — never acquire external dependencies directly
5. Cell handlers must return a map (not nil) — return `{}` if the cell adds nothing

## Testing Cells in Isolation

```clojure
(require '[mycelium.dev :as dev])

;; Basic test
(dev/test-cell :auth/parse-request
  {:input     {:http-request {:body {"auth-token" "tok_abc"}}}
   :resources {}})
;; => {:pass? true, :output {...}, :errors [], :duration-ms 0.42}

;; With dispatch verification
(dev/test-cell :auth/parse-request
  {:input      {:http-request {:body {"auth-token" "tok_abc"}}}
   :resources  {}
   :dispatches [[:success (fn [d] (:auth-token d))]
                [:failure (fn [d] (:error-type d))]]
   :expected-dispatch :success})
;; => {:pass? true, :matched-dispatch :success, ...}
```

## Common Patterns

### Resource-dependent cell
```clojure
(cell/defcell :user/fetch-profile
  {:doc      "Looks up a user profile by user-id from the database. Returns the profile on success, or a not-found error."
   :input    [:map [:user-id :string]]
   :output   [:per-transition
              {:found     [:map [:profile [:map [:name :string] [:email :string]]]]
               :not-found [:map [:error-type :keyword] [:error-message :string]]}]
   :requires [:db]}
  (fn [{:keys [db]} data]
    (if-let [profile (db/get-user db (:user-id data))]
      {:profile profile}
      {:error-type :not-found
       :error-message "User not found"})))
```

### Async cell (external API call)
```clojure
(cell/defcell :api/fetch-data
  {:doc    "Fetches data from an external URL asynchronously. Returns the raw HTTP response."
   :input  [:map [:url :string]]
   :output [:map [:response map?]]
   :async? true}
  (fn [_resources data callback error-callback]
    (future
      (try
        (let [resp (http/get (:url data))]
          (callback {:response resp}))
        (catch Exception e
          (error-callback e))))))
```

### Scaffolding cells from a workflow

Use `generate-stubs` to get pre-wired cell definitions from your workflow:

```clojure
(require '[mycelium.dev :as dev])

(println (dev/generate-stubs workflow-def))
;; Prints defcell forms with schemas and TODO handlers — fill in the logic
```

## Transactional registry changes

Use `cell/trial` when loading or evaluating cells only to inspect them. It
undoes registrations and metadata overrides on both normal return and throw:

```clojure
(require '[mycelium.cell :as cell])

(cell/trial
  (fn []
    (cell/register-spec! :candidate/step candidate-spec)
    (myc/pre-compile candidate-workflow)))
```

For explicit control, `recorder` + `recording` captures the IDs an operation
changes and `undo!` restores only those IDs. Nested recordings are supported.
`registry-snapshot` and `registry-restore!` are available for whole-registry
recovery without a clear-then-repopulate window.

Bind `*overlay*` to an atom of `{cell-id spec}` for a private dry-run registry.
Reads check the overlay first, and registrations, metadata updates, removals,
and composed-cell registrations stay inside it:

```clojure
(binding [cell/*overlay* (atom {})]
  (cell/register-spec! :candidate/step candidate-spec)
  (myc/pre-compile candidate-workflow))
```

Recording and overlays are dynamic-scope mechanisms. They cover synchronous work
and execution contexts that convey Clojure dynamic bindings; do not rely on them
to isolate arbitrary callbacks already running on external threads.
