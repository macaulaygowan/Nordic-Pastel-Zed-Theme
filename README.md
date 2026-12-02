# Nord Pastel Dark
A dark Zed theme with a near-black `#030303` base, `#EAEAEA` accents, and light pastel syntax colours inspired by the [Nord](https://www.nordtheme.com/) palette — soft blues, greens and violets.

![Screenshot](screenshot.png)

## Palette
| Role | Colour |
| --- | --- |
| Background | `#030303` |
| Accent | `#EAEAEA` |
| Text | `#D8DEE9` |
| Frost blue (functions, tags) | `#94CFDC` |
| Ice blue (types) | `#94B4D6` |
| Cyan (constants, numbers) | `#9BD3D1` |
| Green (strings) | `#AECBA2` |
| Violet (keywords) | `#C5A6C9` |
| Slate (comments, punctuation) | `#7C8EA6` / `#8FA3BB` |

## Installation
### As an extension (recommended)
Install from the Zed extension registry: open the Extensions panel (`Ctrl-Shift-X`), search for **Nord Pastel** and install. See the [extension page](https://zed.dev/extensions/nord-pastel-theme) (publishing PR: [zed-industries/extensions#8543](https://github.com/zed-industries/extensions/pull/8543)). To try it before it's published: clone this repo, open the Extensions panel and click **Install Dev Extension**, then select the cloned folder.

### Manually
1. Copy `themes/nord-pastel.json` into your Zed themes directory:

   - **macOS / Linux:** `~/.config/zed/themes/`
   - **Windows:** `%USERPROFILE%\AppData\Roaming\Zed\themes\`

2. Restart Zed (or reload the window), then open the theme selector with `Ctrl-K Ctrl-T` and pick **Nord Pastel Dark**.

### Remote development
Zed resolves themes on the **client** machine. If you use Zed's remote development, place the theme file in the themes directory of the machine running the Zed GUI (your laptop), not the remote server.

## Contributing
Found a colour that doesn't sit right? Open an issue or a pull request — the palette lives in `themes/nord-pastel.json`.

## License
[MIT](LICENSE)
