# Organizing Scenes

Portfolio automatically organizes scenes by namespace into **packages** (one per namespace) and **folders** (namespace path segments). Names are humanized from the namespace segments. Everything is customizable.

## Default Behavior

Scenes in `ui.components.button-scenes` produce:
- A **package** named `"Button scenes"` (from `button-scenes`)
- A **folder** named `"Components"` (from `components`)
- Inside a folder named `"Ui"` (from `ui`)

## Customizing a Package (Namespace)

Call `configure-scenes` from the same namespace as your `defscene`s:

```clj
(ns ui.components.button-scenes
  (:require [portfolio.reagent :as portfolio]))

(portfolio/configure-scenes
 {:title "Button"
  :idx   0         ;; sort order
  :icon  some-icon})
```

## Customizing a Folder

If the folder namespace exists in your project, call `configure-scenes` there. Otherwise use `portfolio.data/register-collection!`:

```clj
(require '[portfolio.data :as data])

(data/register-collection!
 :ui.components
 {:title "My Components"
  :kind  :folder})
```

## Custom Collections

Fully override the automatic organization with named collections:

```clj
;; 1. Tag scenes with a collection keyword
(defscene poor-contrast
  :collection :malpractice
  [:div {:style {:background "#000" :color "#333"}} "Don't do this"])

;; 2. Register the collection
(data/register-collection!
 :malpractice
 {:title "UI Don'ts"
  :kind  :folder})
```

Collections can nest arbitrarily:

```clj
(data/register-collection!
 :atoms      {:title "Atoms"      :kind :folder :collection :design-system})
(data/register-collection!
 :molecules  {:title "Molecules"  :kind :folder :collection :design-system})
(data/register-collection!
 :design-system {:title "Design System" :kind :folder})
```

## Collection Key/Value Reference

| Key | Purpose |
|-----|---------|
| `:title` | Display name in the sidebar |
| `:idx` | Sort index (lower = earlier) |
| `:kind` | `:folder` or `:package` — controls rendering style |
| `:collection` | Parent collection keyword — enables nesting |
| `:icon` | Icon for collapsed/default state |
| `:expanded-icon` | Icon when expanded (overrides `:icon`) |
| `:collapsed-icon` | Icon when collapsed (overrides `:icon`) |
| `:icon-color` | Icon color |
| `:expanded-icon-color` | Icon color when expanded |
| `:collapsed-icon-color` | Icon color when collapsed |
| `:default-folder-icon` | Default icon for nested folders |
| `:default-package-icon` | Default icon for nested packages |

## Icons

An icon is hiccup, an SVG element, or a [`phosphor-clj`](https://github.com/cjohansen/phosphor-clj) reference. Browse icons at [phosphoricons.com](https://phosphoricons.com/).

```clj
(require '[phosphor.icons :as icons])

(data/register-collection!
 :ui-kit
 {:title "UI Kit"
  :icon  (icons/icon :phosphor.regular/cube)})
```
