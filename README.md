# ClearVision v7 — Maintained Fork

[![License](https://img.shields.io/github/license/UzumakiNaruto123er/ClearVision-v7?style=flat-square)](LICENSE)
[![Sass](https://img.shields.io/badge/style-Sass-CC6699?style=flat-square&logo=sass&logoColor=white)](https://sass-lang.com/)
[![Upstream](https://img.shields.io/badge/upstream-ClearVision%2FClearVision--v7-5865F2?style=flat-square)](https://github.com/ClearVision/ClearVision-v7)

A personal, maintained fork of **[ClearVision v7](https://github.com/ClearVision/ClearVision-v7)**, the customizable Discord theme for BetterDiscord and Vencord.

This repository tracks upstream ClearVision while providing a place to maintain and test fork-specific changes independently.

> **Fork status:** The `master` branch was synchronized with upstream and is currently identical to the upstream branch. No independent code changes or Discord compatibility fixes are claimed yet.

## What ClearVision provides

- Customizable accent, status, and channel colors.
- Configurable app, user popout, and user modal backgrounds.
- Light and dark appearance variants.
- Adjustable background shading, positioning, sizing, and filters.
- Custom font and home icon settings.
- Sass source files and separate BetterDiscord/Vencord integration styles.

## Screenshots

<div align="center">
  <img src="https://raw.githubusercontent.com/ClearVision/ClearVision-v7/master/screenshots/treatment-3.jpg" alt="ClearVision v7 theme preview" width="850">
</div>

## Supported clients

- [BetterDiscord](https://betterdiscord.app/)
- [Vencord](https://vencord.dev/)

Compatibility depends on the current Discord client and the relevant client mod. Discord frequently changes its interface, so compatibility should be verified against the Discord build you use. This fork does not claim that every Discord update or third-party plugin is supported.

## Installation

### BetterDiscord

1. Download `ClearVision-v7-BetterDiscord.theme.css` from this repository.
2. Place it in:

   ```text
   %appdata%\betterdiscord\themes
   ```

3. Open Discord's **User Settings → Themes** and enable ClearVision.

### Vencord

1. Download `ClearVision-v7-Vencord.css` from this repository.
2. Place it in:

   ```text
   %appdata%\vencord\themes
   ```

3. Open Discord's **User Settings → Themes** and enable ClearVision.

### Important: hosted stylesheets

The supplied BetterDiscord and Vencord entry files currently import the official ClearVision-hosted base and client-integration stylesheets from `clearvision.github.io`. Therefore, installing those files does **not** automatically make Discord load locally built CSS from this fork.

To test source changes made in this repository, build the project and load the generated CSS from your local build using your client mod's custom CSS/theme workflow. A fork-hosted installation URL requires a separately configured deployment of this fork's build output.

## Using ClearVision

ClearVision is designed to be customized after installation. You can use it with its default appearance or change its colors, background, fonts, and other settings.

### 1. Choose a preset

ClearVision includes several color presets, primarily designed for dark mode:

| Preset | Color style |
|---|---|
| Sapphire | Blue |
| Ruby | Red |
| Amber | Orange |
| Emerald | Green |
| Amethyst | Purple / magenta |
| Halloween | Festive orange |
| Winter | Light blue |

The active appearance also depends on Discord's selected theme (light, dark, darker, or midnight).

### 2. Customize the theme

Open the theme CSS file you installed and find the `:root` section near the top. Change the variables there, save the file, and reload or toggle the theme in Discord.

Common settings include:

| Variable | Controls |
|---|---|
| `--main-color` | Main accent color |
| `--hover-color` | Accent hover color |
| `--success-color` | Success color |
| `--danger-color` | Danger color |
| `--background-image` | Main Discord background |
| `--background-position` | Background alignment |
| `--background-size` | Background scaling |
| `--background-attachment` | Scrolling or fixed background |
| `--background-filter` | Background effects |
| `--user-popout-image` | User profile popout background |
| `--user-modal-image` | User profile modal background |
| `--main-font` | Main interface font |
| `--code-font` | Code block font |
| `--home-icon` | Discord home icon |

Example: change the accent to purple and use a custom background:

```css
:root {
  --main-color: #9b59b6;
  --hover-color: #804399;
  --background-image: url("https://example.com/your-background.jpg");
  --background-position: center;
  --background-size: cover;
}
```

Use an image URL that is publicly accessible over HTTPS. The comments in the theme file describe the available settings and their defaults. You can also use the [Customization](#customization) section below as a reference.

### 3. Use the online theme

If your client supports remote themes or custom CSS, you can use the official hosted ClearVision stylesheet:

- [ClearVision v7 — main.css](https://clearvision.github.io/ClearVision-v7/main.css)
- [ClearVision v7 — BetterDiscord integration](https://clearvision.github.io/ClearVision-v7/betterdiscord.css)
- [ClearVision v7 — Vencord integration](https://clearvision.github.io/ClearVision-v7/vencord.css)

For a remote setup, load the base stylesheet and the integration stylesheet for your client. Add your own `:root` variables through the client's custom CSS feature.

**Fork note:** Those URLs are hosted by the original ClearVision project. They do not point to this fork's generated files. The repository's downloadable theme entry files also currently import those upstream URLs. To use changes made specifically in this fork, build the project and load the generated CSS from your own local or deployed copy.

### 4. Use the theme editor

The community-made [ClearVision v7 Theme Editor](https://therealjustsnow.github.io/v7-editor) provides a visual way to configure theme variables. It was created by [Snow](https://github.com/therealjustsnow).

The editor is a separate community tool, not part of this repository. Check its output and compatibility before applying generated CSS.

### 5. Plugins and compatibility

ClearVision primarily themes Discord's interface; it does not guarantee custom styling for every plugin. The original project aims to address compatibility for widely used plugins where practical, but plugin updates and Discord interface changes can require separate fixes.

## Customization

The theme's settings are defined in the client theme entry files. Edit the variables inside the `:root` block to change the appearance.

Example:

```css
:root {
  --main-color: #2780e6;
  --hover-color: #1e63b3;
  --success-color: #43b581;
  --danger-color: #982929;

  --background-image: url("https://example.com/background.jpg");
  --background-position: center;
  --background-size: cover;
}
```

Use direct HTTPS image URLs for background images. The source comments document the available variables and their default values.

## Build from source

### Requirements

- [Node.js](https://nodejs.org/) and npm
- [pnpm](https://pnpm.io/)
- Git

The repository uses Sass and PostCSS to compile and prefix the theme stylesheets.

### Install dependencies

```bash
pnpm install
```

### Build all outputs

```bash
pnpm run build
```

The build scripts generate:

| Output | Purpose |
|---|---|
| `public/` | Compressed CSS output |
| `public-unminified/` | Expanded, readable CSS output |
| Repository root / `dist` build targets | Additional distribution stylesheets |

### Compile and test source styles

```bash
pnpm run test
```

This compiles the source and distribution styles into the `test/` directory. It is a compilation check, not an automated test of Discord runtime compatibility.

### Other scripts

```bash
pnpm run build-addons
pnpm run format
```

- `build-addons` compiles the addon styles.
- `format` formats repository files with Prettier.

## Upstream and maintenance

- **This fork:** [UzumakiNaruto123er/ClearVision-v7](https://github.com/UzumakiNaruto123er/ClearVision-v7)
- **Original project:** [ClearVision/ClearVision-v7](https://github.com/ClearVision/ClearVision-v7)
- **Upstream releases:** [ClearVision v7 releases](https://github.com/ClearVision/ClearVision-v7/releases)
- **Upstream issues:** [ClearVision issues](https://github.com/ClearVision/ClearVision-v7/issues)

Upstream changes are incorporated into this fork as they are reviewed. Fork-specific changes should be documented here and kept separate from claims about the original project's features.

## Credits and license

ClearVision is created and maintained by the **ClearVision Team** and its contributors. This repository is a fork; it does not claim original authorship of the upstream theme.

The project is distributed under the [Apache License 2.0](LICENSE). See the license file for the terms governing use, modification, and redistribution.
