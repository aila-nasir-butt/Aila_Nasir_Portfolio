# SCSS structure

- `_variables.scss`: shared color, typography-related and transition variables.
- `_mixins.scss`: reusable hover and pill mixins.
- `_base.scss`: global rules using variables.
- `_components.scss`: nested component styling and mixin usage.
- `main.scss`: entry point importing all partials.

Compile with `sass scss/main.scss css/sass-components.css`. The website loads `style.css` as its full existing custom design stylesheet; `sass-components.css` is an additional compiled SCSS output and should be loaded after `style.css` only if you want the SCSS partial styles to override matching components.
