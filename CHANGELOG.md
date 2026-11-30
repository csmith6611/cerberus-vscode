# 0.1.0

Initial development MVP: token picker, context-aware completions, conditional-value hovers, deprecation metadata and an explicit project-config exporter.

# 0.2.0

Colour swatches after colour token strings, with a split swatch for tokens whose value differs by condition (e.g. `_dark`). Toggle with `cerberus.colorSwatches`.

# 0.3.0

Tokens load automatically from `panda.config.*` in trusted workspaces (separate process, in memory); no exported JSON needed. A `cerberus.tokens.json` beside the config still takes precedence. Toggle with `cerberus.autoGenerate`. The exporter now finds `@pandacss/node` through `@pandacss/dev` (pnpm). Larger swatches, and an editor title-bar button to cycle swatches between both, light and dark (`cerberus.swatchMode`).

# 0.4.0

Brand theme variants: `config.themes` (e.g. Elysium) are exported and applied based on the app's static `data-panda-theme`, so semantic tokens resolve through that brand's primitives. New `auto` swatch mode (default) follows `data-color-mode`. New `cerberus.theme` setting overrides detection.

# 0.4.1

Theme and colour-mode detection scans the whole workspace (monorepos), preferring matches inside the app root, then the highest in the repo, instead of only `layout`/`_document`/`index`-style files.

# 0.4.2

Panda v2 support: projects on `@pandacss/dev` 2.x load through `@pandacss/dev/node`'s `loadConfig` (v1 projects are unchanged). Tested with Panda 1.12.1 and 2.4.0.

# 0.5.0

Panda v2 design-system spec support. On v2, generated tokens now come from the compiler's spec (Panda's own resolution, including derived tokens such as negative spacing), falling back to `loadConfig`. A spec file (`panda codegen --spec cerberus.tokens.json`) is also accepted as an index. Themed aliases resolve through the theme's primitives, matching the runtime CSS variables rather than the spec's base-resolved flat values. Spec `deprecatedReason` is shown as the deprecation message.

Also: CSS variable names in hovers and a **Copy CSS Variable** command; the defining preset or config file in hovers (v2); warnings for deprecated tokens in open editors (`cerberus.deprecations`); recipe variant completions and hovers for recipe components (`<Button palette="…">`) and `styled-system/recipes` calls. CSS variables and recipes also come from v1 configs.

# 0.5.5

Publisher set up for the Visual Studio Marketplace (`ConnorSmith`). Dependencies are pinned to exact versions.

# 0.5.6

Faster completions: hover details are built only for the focused item, and alias resolution uses a name index. Only files matching `cerberus.manifestGlob` trigger a reload, not every JSON write. Multiple `panda.config` files generate concurrently, and their processes are stopped when a config is saved, on **Refresh Tokens** and on shutdown. Generation errors are always reported. Manifests with unsafe token or CSS variable names are rejected, and very deep or branching alias chains resolve as unresolved instead of hanging. Release builds run with a read-only token; actions are pinned to commit SHAs.

# 0.6.0

Per-file brand themes and colour modes. Each file now uses the `data-panda-theme` / `data-color-mode` of its nearest layout (`layout`, `template`, `_document`, `_app`, `App`, `root`, `index`, `main`) in its folder or above, so portals in one app that set different themes in nested layouts each preview their own; files outside any layout's folder keep the previous app-wide detection. Hovers show the theme and colour mode with where each came from, and the output channel lists every file where they were found. Theme changes no longer regenerate tokens.

New `cerberus.themes` setting maps folders or files (relative to the workspace folder) to a `theme` and/or `mode`, for themes set at runtime or that detection gets wrong; the longest matching path wins and takes precedence over `cerberus.theme`.

Colour swatches now sit before the token string by default, like VS Code's CSS colour decorators. New `cerberus.swatchPosition` setting (`before` or `after`) moves them back after the token.
