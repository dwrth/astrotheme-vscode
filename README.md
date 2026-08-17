# AstroTheme for VS Code / Cursor

Port of [AstroNvim/astrotheme](https://github.com/AstroNvim/astrotheme) palettes to VS Code and Cursor.

Ghostty themes already ship upstream: [`extras/ghostty`](https://github.com/AstroNvim/astrotheme/tree/main/extras/ghostty).

## Palettes

| Theme | Type |
| --- | --- |
| **AstroDark** | dark (default) |
| **AstroLight** | light |
| **AstroMars** | dark, warm |
| **AstroJupiter** | light, warm |

Syntax + UI colors follow astrotheme groups (`syntax.lua`, `treesitter.lua`, `base.lua`, `lsp.lua`). ANSI terminal colors match official Ghostty extras.

## Install (Cursor)

```sh
ln -sfn "$(pwd)" ~/.cursor/extensions/astrotheme-0.1.0
```

Reload window (`Developer: Reload Window`). Then **Color Theme** → `AstroDark` (or Light / Mars / Jupiter).

Or: Command Palette → **Developer: Install Extension from Location…** → this folder.

## Install (VS Code)

```sh
ln -sfn "$(pwd)" ~/.vscode/extensions/astrotheme-0.1.0
```

Reload. **Color Theme** → `AstroDark`.

## Regenerate

```sh
python3 scripts/generate.py
```

## License

GPL-3.0. Derived from [AstroNvim/astrotheme](https://github.com/AstroNvim/astrotheme).
