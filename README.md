# Christmas

A cozy Christmas theme for [Omarchy](https://omarchy.org/), with evergreen panels, warm lights, cream text, and holly-red accents.

![Christmas theme preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/belph3g0r/omarchy-christmas-theme.git && omarchy icons set Papercraft
```

`omarchy theme install` clones and applies the Christmas theme, including its colors, splash colors, and wallpaper set. The second command selects the theme's recommended Papercraft icons. From the menu, choose **Install → Style → Theme**, paste the repository URL, then run `omarchy icons set Papercraft` in a terminal.

To update the installed theme later:

```bash
omarchy theme update && omarchy theme refresh
```

## Palette

![Palette swatches with names and hex values](assets/palette.png)

## Wallpapers

Cycle backgrounds with **Super + Ctrl + Space** or `omarchy theme bg next`.

| Preview | Background | Resolution | Scene |
| --- | --- | --- | --- |
| [![Golden ornaments](assets/background-thumbnails/1-golden-ornaments.jpg)](backgrounds/1-golden-ornaments.jpg) | `1-golden-ornaments.jpg` | 2294×1530 | Gold and red baubles in warm lights |
| [![Midnight ornament](assets/background-thumbnails/2-midnight-ornament.jpg)](backgrounds/2-midnight-ornament.jpg) | `2-midnight-ornament.jpg` | 3840×2160 | Red ornament against a dark evergreen tree |
| [![Christmas street](assets/background-thumbnails/3-christmas-street.jpg)](backgrounds/3-christmas-street.jpg) | `3-christmas-street.jpg` | 1920×1280 | A town street dressed in Christmas lights |
| [![Christmas interior](assets/background-thumbnails/4-pR4PKef.jpg)](backgrounds/4-pR4PKef.jpeg) | `4-pR4PKef.jpeg` | 1920×1280 | Illustrated Christmas interior; enlarged from 1500×1000 |
| [![Christmas market](assets/background-thumbnails/5-christmas-market.jpg)](backgrounds/5-christmas-market.jpg) | `5-christmas-market.jpg` | 4522×3382 | Snowy Christmas market square |
| [![Evergreen lights](assets/background-thumbnails/6-evergreen-lights.jpg)](backgrounds/6-evergreen-lights.jpg) | `6-evergreen-lights.jpg` | 3840×2160 | Evergreen branches and warm lights |

Wallpaper credits and image terms are in [CREDITS.md](CREDITS.md).

## Icons and splash

`icons.theme` records **Papercraft** as the recommended Omarchy icon set. Icon sets are selected separately from color themes, so apply it with:

```bash
omarchy icons set Papercraft
```

The boot splash uses Omarchy's built-in logo with this theme's colors; themes do not provide a custom splash image.

## License

The palette and theme documentation are MIT licensed; see [LICENSE](LICENSE). Wallpapers and the preview image retain their source terms, listed in [CREDITS.md](CREDITS.md).
