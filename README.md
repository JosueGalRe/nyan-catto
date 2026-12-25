# Nyan Catto for Zen Browser

Nyan Cat and friends walk across a 24 px row between the tabs and media controls. Bongo Cat can sit at the top of the sidebar or peek around its edge. Both work with fixed and floating sidebars. All five GIFs are embedded in [chrome.css](chrome.css).

## Bongo Cat position

- **Center** (default), **Left** and **Right** place Bongo at the top.
- **Side** puts Bongo on the edge facing the page and frees up the top row. Move the sidebar to the right and Bongo flips to match.

## Install with userChrome.css

1. Open `about:support` in Zen and open the **Profile Folder**. Create a `chrome` folder inside it if needed.
2. Save [chrome.css](https://raw.githubusercontent.com/JosueGalRe/nyan-catto/main/chrome.css) as `chrome/nyan-catto.css`.
3. Create or edit `chrome/userChrome.css`. Add `@import url("nyan-catto.css");` at the top, before any style rules.
4. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. Create the preferences below for the features you want.
5. Restart Zen.

| Preference | Type | Value |
| --- | --- | --- |
| `z0.catto.nyancats` | Boolean | `true` to show the parade |
| `z0.catto.bongocat` | Boolean | `true` to show Bongo Cat |
| `z0.catto.bongocat.position` | String | `left`, `right` or `side`. Reset to center. |

## Already have Nyan Catto Mod 1.0.1 in Zen Mods?

Skip the `userChrome.css` steps. In your profile, back up `chrome/zen-themes/00aeb359-cce5-4eb5-8c5c-5f928a715664/` and replace its `chrome.css` and `preferences.json` with the files from this fork. Reopen **Settings → Zen Mods** and toggle **Nyan Catto Mod** off and on to rebuild the stylesheet. Open its settings to enable **Show Bongo Cat** and choose **Bongo Cat position**.

This fork uses the `z0.catto.*` preferences from the 1.0.1 store version. If you used the `mod.nyancats.*` keys from upstream, set your preferences again.

Fork of [RayZ3R0/nyan-catto](https://github.com/RayZ3R0/nyan-catto) · [MIT license](LICENSE)
