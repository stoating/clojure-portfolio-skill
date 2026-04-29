# defscene

`defscene` defines a named scene — a component in a specific state. It is Portfolio's primary building block.

## Minimal

```clj
(defscene button
  [:button.button "I am a button"])
```

## Full Syntax

```clj
(defscene scene-name
  "Optional Markdown docstring"
  :title    "Override the humanized sidebar name"
  :params   {:key "value"}        ;; initial data, or an atom
  :on-mount   (fn [params] ...)   ;; called on mount, receives params
  :on-unmount (fn [params] ...)   ;; called on unmount, receives params
  :collection :my-collection      ;; assign to a named collection
  :icon       some-icon           ;; sidebar icon
  [params portfolio-opts]         ;; destructure params + layout state
  (render-component params))
```

## Adapters

`defscene` is provided by a namespace matching your rendering library. Portfolio does **not** depend on these libraries — pull them in yourself.

| Library | Namespace |
|---------|-----------|
| Reagent (React < 18) | `portfolio.reagent` |
| Reagent (React 18+) | `portfolio.reagent-18` |
| Rum (React < 18) | `portfolio.rum` |
| Rum (React 18+) | `portfolio.react-18` |
| Replicant | `portfolio.replicant` |
| React / Helix / UIx (React < 18) | `portfolio.react` |
| React / Helix / UIx (React 18+) | `portfolio.react-18` |
| Dumdom | `portfolio.dumdom` |
| DOM API | `portfolio.dom` |
| HTML strings | `portfolio.html` |

```clj
;; Reagent
(ns my.button-scenes
  (:require [portfolio.reagent :refer-macros [defscene]]))

;; Replicant
(ns my.button-scenes
  (:require [portfolio.replicant :refer-macros [defscene]]))
```

## Params

`:params` gives Portfolio access to the component's input data, enabling REPL tinkering, `tap>`, and search indexing. `:param` is an alias.

```clj
;; Inline function body
(defscene submit-button
  :params {:label "Submit" :disabled? false}
  [params]
  [:button {:disabled (:disabled? params)} (:label params)])

;; Reuse an existing function
(defn render-button [{:keys [label disabled?]}]
  [:button {:disabled disabled?} label])

(defscene submit-button
  :params {:label "Submit" :disabled? false}
  render-button)
```

## Stateful Scenes (Atoms)

Pass an atom as `:params` and the scene re-renders on every change:

```clj
(defscene counter
  :params (atom {:count 0})
  [store]
  [:div
   [:p "Count: " (:count @store)]
   [:button {:on-click #(swap! store update :count inc)} "+"]])
```

Portfolio watches **all** atoms nested anywhere in `:params` — you can pass a map or vector containing multiple atoms.

## Lifecycle Hooks

```clj
(defscene ticker
  :params (atom {:tick 0})
  :on-mount (fn [store]
              (swap! store assoc :interval
                (js/setInterval #(swap! store update :tick inc) 1000)))
  :on-unmount (fn [store]
                (js/clearInterval (:interval @store)))
  [store]
  [:p "Ticks: " (:tick @store)])
```

`:on-mount` and `:on-unmount` receive the same argument passed to the component function.

## Portfolio Options (Second Argument)

The second destructured argument exposes Portfolio's current layout state:

```clj
(defscene responsive-card
  :params {:title "Hello"}
  [params {:keys [viewport/width background/background-color]}]
  [:div {:style {:width width :background background-color}}
   (:title params)])
```

## Docstrings

Markdown docstrings render above the scene (toggled by the docs toolbar button):

```clj
(defscene empty-state
  "Shown when **no results** are found.

  - Keep the message short
  - Always include an action CTA"
  (EmptyState {:message "Nothing here yet"}))
```

## Key/Value Reference

| Key | Purpose |
|-----|---------|
| `:title` | Override the humanized scene name in the sidebar |
| `:params` / `:param` | Initial data passed to the render function |
| `:on-mount` | Called when the scene mounts; receives params |
| `:on-unmount` | Called when the scene unmounts; receives params |
| `:collection` | Assign to a named collection (see [organization.md](organization.md)) |
| `:icon` | Custom sidebar icon — hiccup, SVG element, or `phosphor-clj` ref |
| `:selected-icon` | Icon override when the scene is selected |
| `:icon-color` | Icon color |
| `:selected-icon-color` | Icon color when selected |
