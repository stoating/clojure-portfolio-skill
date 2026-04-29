# Anti-Patterns

## Setup

**Missing `"classpath:public"` in shadow-cljs `:dev-http`**

Portfolio's JS/CSS assets are bundled inside the jar and served from the classpath. Without `"classpath:public"`, the Portfolio UI loads a blank page.

```clj
;; Wrong
:dev-http {8080 "public"}

;; Right
:dev-http {8080 ["public" "classpath:public"]}
```

---

**Forgetting the adapter dependency**

Portfolio does not depend on Reagent, React, Replicant, etc. If you use `portfolio.reagent`, you must also declare `reagent` in your `deps.edn`.

---

**Requiring a scene namespace in a production build**

If scene namespaces are reachable from your production entry namespace, they will be included in the production bundle even with `:portfolio/enabled? false`. Exclude scene source paths from production `:source-paths` instead.

---

## Scenes

**Using a function reference without `:params`**

Portfolio can display scene source code only for inline components and the `[params] body` form. A bare function reference shows no code preview.

```clj
;; No code preview
(defscene my-btn render-button)

;; Has code preview
(defscene my-btn
  :params {:label "Click"}
  [params]
  (render-button params))
```

---

**Dereferencing an atom inside the scene body instead of passing it as `:params`**

Portfolio cannot track atoms it doesn't know about. Scenes that deref atoms directly in the body will not re-render when those atoms change from the REPL.

```clj
;; Won't re-render on REPL tap> or atom change
(defscene broken
  [:div @my-atom])

;; Re-renders on atom change
(defscene working
  :params my-atom
  [store]
  [:div @store])
```

---

**Starting the Portfolio UI more than once**

Calling `(ui/start!)` multiple times re-initializes the UI and can produce duplicate state. Call it once, typically from your `:runner-ns` or a dedicated dev namespace that is only loaded once.

---

## UI Customization

**Background default option has no effect**

Portfolio persists your chosen background in `localStorage`. If `:background/default-option-id` appears to be ignored, clear `localStorage` for the Portfolio host in your browser's DevTools.

---

**CSS not applying to scenes**

Scenes render inside an `<iframe>`. Your app's global CSS is not inherited — you must explicitly include it via `:css-paths` in `ui/start!` or `:portfolio.ui/config` in `shadow-cljs.edn`.

---

## Organization

**Calling `configure-scenes` from the wrong namespace**

`configure-scenes` configures the collection for the namespace it is called from. Calling it from a utility namespace instead of the scene namespace will attach the config to the wrong collection.

```clj
;; Wrong — configures util.helpers, not ui.button-scenes
(ns util.helpers
  (:require [portfolio.reagent :as portfolio]))
(portfolio/configure-scenes {:title "Buttons"})

;; Right — called from the scene namespace
(ns ui.button-scenes
  (:require [portfolio.reagent :as portfolio]))
(portfolio/configure-scenes {:title "Buttons"})
```
