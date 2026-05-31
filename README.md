# zed-vscode-colors

My personal [Zed](https://zed.dev) configuration tuned to look like **VS Code Dark+**.

## Contents

| File | Purpose |
|------|---------|
| `settings.json` | Editor settings — JetBrains Mono 14 / line-height ~2.14, format-on-save + ESLint fix, inline code actions, larger UI font |
| `keymap.json` | Key bindings (VSCode base + a few overrides) |
| `themes/vscode-dark-plus-soft-clear.json` | Custom dark theme (VS Code Dark+ palette) |

## Install

Copy the files into your Zed config directory (`~/.config/zed/`):

```bash
cp settings.json keymap.json ~/.config/zed/
cp themes/vscode-dark-plus-soft-clear.json ~/.config/zed/themes/
```

Then in Zed pick the theme **VS Code Dark Plus Soft Clear** (Cmd+Shift+P → `theme selector`).

> Theme files are not hot-reloaded — reselect the theme or restart Zed after editing.

## Theme highlights

- Background `#1E1E1E` (VS Code dark)
- Keyword tím `#C586C0`, function vàng `#DCDCAA`, type/tag teal `#4EC9B0`
- string `#CE9178`, number `#B5CEA8`, comment xanh lá `#6A9955`
- variable `#5BA8E8` vs property `#9CDCFE` (distinct shades for `a.b`)
- brackets `(){}[]<>` xám trắng `#D4D4D4`
- `accents` array set so the Settings "User" badge stays readable
