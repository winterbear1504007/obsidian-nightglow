# Publishing Nightglow

## Before submission

- Capture a genuine screenshot of Nightglow running in Obsidian.
- The repository preview is currently `screenshots/nightglow.webp` (recommended preview dimensions: 512 × 288).
- Confirm the author in `manifest.json` is correct.
- The manifest version is `1.0.0`; the GitHub release tag must also be `1.0.0`.
- Nightglow currently supports Dark mode only.

## GitHub release

The release tagged `1.0.0` must include `manifest.json` and `theme.css` as binary release assets. The files committed at the repository root are not a substitute for attaching them to the release.

A repository workflow at `.github/workflows/attach-release-assets.yml` uploads these two files to the matching release whenever the theme files or workflow are pushed to `main`. Check the Actions tab to confirm it completed successfully.

## Submit to Obsidian

1. Sign in at https://community.obsidian.md using an Obsidian account.
2. Connect the GitHub account that owns this public repository.
3. Open Themes → New theme.
4. Enter this repository URL.
5. Set screenshot path to `screenshots/nightglow.webp`.
6. Select Dark as the supported mode and submit.

Official instructions: https://docs.obsidian.md/Themes/App%20themes/Submit%20your%20theme
