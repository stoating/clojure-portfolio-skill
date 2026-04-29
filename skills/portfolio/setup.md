# Setup

## Install

**tools.deps (`deps.edn`):**
```clj
no.cjohansen/portfolio {:mvn/version "2026.03.1"}
```

**Leiningen (`project.clj`):**
```clj
[no.cjohansen/portfolio "2026.03.1"]
```

## Starting the UI

Require `portfolio.ui` and call `start!` from a dev namespace or your shadow-cljs `:runner-ns`:

```clj
(require '[portfolio.ui :as ui])

;; Minimal — no config
(ui/start!)

;; With config
(ui/start!
 {:config
  {:css-paths ["/styles/app.css"]
   :background/default-option-id :dark-mode}})
```

## shadow-cljs Setup

### `:portfolio` build target (recommended)

Automatically loads every namespace whose name ends in `-scenes`:

```clj
;; shadow-cljs.edn
{:deps {:aliases [:dev]}
 :dev-http {8080 ["dev-resources/public" "classpath:public"]}
 :builds
 {:portfolio
  {:target :portfolio
   :runner-ns my.dev.portfolio         ;; omit to use defaults
   :portfolio.ui/config {:css-paths ["/styles/app.css"]}  ;; or configure here
   :dev {:output-dir "dev-resources/public/js"}}}}
```

- `"classpath:public"` in `:dev-http` is **required** — serves Portfolio's bundled JS/CSS from the jar.
- `:runner-ns` is where you call `ui/start!`. Omit it and Portfolio starts with no configuration.
- Configure the UI directly in `shadow-cljs.edn` via `:portfolio.ui/config` if you don't need a runner namespace.

### Standard browser target (manual)

If you use a regular `:browser` target, require your scene namespaces and start the UI yourself:

```clj
(ns my.dev.portfolio
  (:require [portfolio.ui :as ui]
            my.button-scenes
            my.form-scenes))

(ui/start! {:config {:css-paths ["/styles/app.css"]}})
```

### Separate dev server (shadow-cljs + Leiningen)

Add to `project.clj` so Leiningen serves Portfolio's assets:

```clj
:resource-paths ["classpath:public"]
:dependencies [...
               [no.cjohansen/portfolio "2026.03.1"]]
```

## REPL Usage

Render any value in Portfolio without defining a scene — just `tap>` it:

```clj
;; In your REPL — any ClojureScript REPL connected to the running build
(tap> (MyComponent {:text "test data"}))
```

Portfolio renders it under a dedicated **Tapped** folder in the sidebar. Great for quickly inspecting component output without committing to a named scene.

## Search

Search is opt-in. Enable it by passing an index to `start!`:

```clj
(require '[portfolio.ui.search :as search]
         '[portfolio.ui :as ui])

(ui/start!
 {:config {:css-paths ["/styles/app.css"]}
  :index (search/create-index)})
```

`create-index` returns a `portfolio.ui.search.protocols/Index`. Implement that protocol to fully customize indexing, search, and result preparation.

## Disabling in Production

### Preferred: exclude scene namespaces from the production build

Keep scenes in a dedicated directory (`dev/`, `scenes/`, a `:dev` alias) that is absent from your production `:source-paths`. Zero config, zero risk.

### Compiler option

Add to your production ClojureScript compiler options:

```clj
{:main "myns.prod"
 :optimizations :advanced
 :portfolio/enabled? false}
```

### Closure define

Set `portfolio.core/enabled` to `false` via a [Closure define](https://clojurescript.org/reference/compiler-options#closure-defines). Closure defines can be set in compiler options, shadow-cljs config, or via `goog-define` overrides.
