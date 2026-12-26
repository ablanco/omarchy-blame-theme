# Blame! — Omarchy Theme

A dark [Omarchy](https://omarchy.org/) theme inspired by Tsutomu Nihei's manga **BLAME!**.

![Blame! theme preview](preview.png)

## Palette

Muted, weathered concrete neutrals paired with a sharp Netsphere cyan accent for clear focus and selection states without harsh high contrast:

| Role | Color |
| --- | --- |
| Background | `#171716` |
| Surface (`lighter_background`) | `#262624` |
| Foreground | `#cfcdc5` |
| Muted | `#7d7c77` |
| Accent | `#56cbe8` |
| Selection | `#233840` |
| Red | `#cc6f6a` |
| Yellow | `#c7ad77` |
| Orange | `#cf8e61` |
| Green | `#87a88a` |
| Cyan | `#82a6b5` |
| Blue | `#8097b0` |
| Magenta | `#a68a9f` |

Includes custom `t3code.json` and `t3code.css` overrides for sharper section dividers and better readability in T3 Code.

## Backgrounds

Nine curated wallpapers sourced from *BLAME!* color plates, *BLAME! and So On*, and the *Gekijouban BLAME!* artbooks:

1. `1-cyan-abyss.jpg`
2. `2-blue-conduits.jpg`
3. `3-abandoned-nest.jpg`
4. `4-girder-mist.jpg`
5. `5-crimson-tower.jpg`
6. `6-chasm-laser.jpg`
7. `7-reflection-void.jpg`
8. `8-backup-embryo.jpg`
9. `9-snow-arches.jpg`

Cycle backgrounds with `omarchy theme bg next` (or `Super + Ctrl + Space`).

### Companion intros

Each background ships a tailored 5-second H.264 intro video in `backgrounds/intros/` that plays when switching themes, picking a background, or logging in, settling cleanly onto the still image (caustic rays and bubbles, Netsphere scanline and pulsing Safeguard panel, drifting concrete mist, rolling industrial fog, crimson power surge, Gravitational Beam ignition, awakening water shimmer, organic cocoon pulse, and falling snow). Toggle them with `omarchy theme bg intro toggle`.

## Installation

```bash
omarchy theme install https://github.com/ablanco/omarchy-blame-theme
```

Or open `Super + Space` → **Install → Style → Theme** and paste the repository URL.

Switch to it with:

```bash
omarchy theme set blame
```

## Updating & Removing

```bash
omarchy theme update
omarchy theme remove blame
```

## License

This theme configuration is licensed under the [MIT License](LICENSE). All artwork in `backgrounds/` belongs to Tsutomu Nihei and its respective rights holders.
