# Nightglow for Obsidian

![Nightglow preview](./screenshots/nightglow.webp)

Nightglow is an original, dark-only Obsidian theme built around deep plum-black surfaces, clear typography, luminous cyan links and headings, and restrained violet/rose accents.

Its visual direction takes inspiration from **Obsidianite** by Benny Guo ([original repository](https://github.com/bennyxguo/Obsidian-Obsidianite)), whose distinctive dark palette and cyan/pink highlights are worth keeping alive. Nightglow is a fresh implementation using current Obsidian theme variables and simpler selectors; it is not an official continuation of Obsidianite.

## Install

1. Open your Obsidian vault's configuration folder (`.obsidian`).
2. Open or create the `themes` folder.
3. Copy the complete `Nightglow` folder into `themes`, so the structure is:

   ```text
   YourVault/
   └── .obsidian/
       └── themes/
           └── Nightglow/
               ├── manifest.json
               └── theme.css
   ```

4. In Obsidian, open **Settings → Appearance → Themes**, then select **Nightglow**.
5. Set the app color scheme to **Dark**.

## Typography

Rubik is an optional font choice, matching the original Obsidianite recommendation. Nightglow does not download fonts or make network requests. If Rubik is not installed, it falls back to your system UI font. JetBrains Mono is also optional for code; any available monospace font will work.

## Palette

| Role | Color |
|---|---|
| Main background | `#100e17` |
| Raised surface | `#181520` |
| Cyan accent | `#43cfe4` |
| Violet accent | `#c5a5ec` |
| Rose accent | `#ed9fbe` |
| Main text | `#d0cdda` |
| Muted text | `#a39daf` |

## Customize

The main palette is in the `.theme-dark` block near the top of `theme.css`. Change `--background-*` for surfaces, `--text-accent` for the primary accent, and `--h1-color` through `--h6-color` for heading colors.

## Credits

- Visual inspiration: [Obsidianite by Benny Guo](https://github.com/bennyxguo/Obsidian-Obsidianite) (MIT-licensed project, last documented update in 2024).
- Built against Obsidian's [official theme guidelines](https://docs.obsidian.md/Themes/App%20themes/Theme%20guidelines) and [sample theme](https://github.com/obsidianmd/obsidian-sample-theme).

Nightglow is an independent personal theme and is not affiliated with Obsidian or the original Obsidianite author.
