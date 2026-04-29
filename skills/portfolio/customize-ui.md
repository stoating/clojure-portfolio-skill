# Customizing the Portfolio UI

All UI tools are optional. Configure them via `ui/start!` or (for shadow-cljs) via `:portfolio.ui/config` in `shadow-cljs.edn`.

## Background

Sets a background color and adds a class to the `<html>` or `<body>` element — useful for toggling dark/light mode in your CSS.

```clj
(ui/start!
 {:config
  {:background/default-option-id :dark-mode}})
```

Custom background options:

```clj
(ui/start!
 {:config
  {:background/options
   [{:id    :light
     :title "Light (.light-mode)"
     :value {:background/background-color "#f8f8f8"
             :background/document-class   "light-mode"}}
    {:id    :dark
     :title "Dark (.dark-mode)"
     :value {:background/background-color "#1a1a1a"
             :background/document-class   "dark-mode"}}]
   :background/default-option-id :dark}})
```

Background `:value` keys:

| Key | Effect |
|-----|--------|
| `:background/background-color` | CSS color for the Portfolio canvas (surrounding the scene) |
| `:background/document-class` | Class string added to the `<html>` element of the scene iframe |
| `:background/body-class` | Class string added to the `<body>` element of the scene iframe |
| `:background/document-data` | Map of dataset properties set on `<html>` — e.g. `{:theme "dracula"}` → `data-theme="dracula"` |

**Note:** the background choice is persisted in `localStorage`. If `:background/default-option-id` appears to have no effect, clear local storage.

## Viewport

Sets the iframe dimensions to aid responsive design testing.

```clj
(ui/start!
 {:config
  {:viewport/options
   [{:title "Auto"
     :value {:viewport/width "100%" :viewport/height "100%"}}
    {:title "iPhone 15 Pro"
     :value {:viewport/width 393 :viewport/height 852}}
    {:title "iPad Air"
     :value {:viewport/width 820 :viewport/height 1180}}]}})
```

Fixed default viewport (hides the viewport picker):

```clj
(ui/start!
 {:config
  {:viewport/options  []
   :viewport/defaults {:viewport/width 390 :viewport/height 844
                       :viewport/padding [16 16 16 16]}}})
```

`:viewport/padding` accepts a single number or `[top right bottom left]`.

## Grid

Displays a CSS grid overlay in the scene background.

```clj
(ui/start!
 {:config
  {:grid/options
   [{:title "5 × 20 px"
     :value {:grid/offset 0 :grid/size 20 :grid/group-size 5}}
    {:title "No grid"
     :value {:grid/size 0}}]}})
```

## Docs & Code Display

- **Docs tool:** toggles Markdown docstrings above scenes. On by default.
- **Code tool:** toggles the `defscene` body source. Off by default. Only works for inline components (not function references).

## Split Windows & Compare

The window-splitting tool lets you run multiple panes simultaneously — view the same scene at different viewport sizes, or different scenes side by side with the compare tool.

## Custom CSS

Scenes render inside an iframe with no default styles. Add your app's CSS:

```clj
(ui/start!
 {:config {:css-paths ["/styles/app.css" "/styles/tokens.css"]}})
```

Or in `shadow-cljs.edn`:

```clj
:portfolio.ui/config {:css-paths ["/styles/app.css"]}
```

CSS files reload automatically when changed by shadow-cljs or figwheel-main.

## Custom Canvas HTML

Add custom HTML to the scene iframe (e.g. web component polyfills, font `<link>` tags). See the [custom-html Portfolio docs](https://github.com/cjohansen/portfolio/blob/main/docs/portfolio/custom-html.md).

## Disable Portfolio Documentation Button

The built-in Portfolio documentation link appears in the sidebar when running on localhost. To hide it:

```clj
(ui/start!
 {:config {:portfolio-docs? false}})
```
