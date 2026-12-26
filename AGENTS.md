# AGENTS.md

Omarchy dark theme repository inspired by Tsutomu Nihei's **BLAME!**, published for the Omarchy Theme Marketplace (`omarchy-blame-theme` → install name `blame`).

## Design intent

- **Palette (`colors.toml`)**: Muted, neutral weathered-concrete darks at balanced contrast—avoid cold pure blacks or harsh white-on-black contrast. Keep `accent` sharp and active (Netsphere cyan) so focus borders, active tabs, and selected rows stand out clearly against the stone background.
- **T3 Code overrides (`t3code.json`, `t3code.css`)**: Intentionally shipped to override Omarchy's default template, which mixes panel borders at 12% and leaves section dividers barely visible on this palette. Because both files contain literal hex values rather than template tokens, update them in lockstep whenever you change `colors.toml`.
- **Single source of truth for other apps**: Let Omarchy generate terminals, bar, Neovim, Hyprland, btop, and the rest from `colors.toml`. Ship color/asset files only—avoid `.lua`, terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`), `vscode.json`, and symlinks, which Omarchy drops when installing from a git repo.

## Backgrounds & preview

- **Artwork scope**: Keep `backgrounds/` strictly to authentic Tsutomu Nihei / *BLAME!* artwork (color plates from *BLAME!*, *BLAME! and So On*, and *Gekijouban BLAME!* artbooks; `9-snow-arches.jpg` is the one intentional monochrome holdover).
- **Format**: Place images directly in `backgrounds/` named `N-<slug>.jpg`, at least 1920×1080 landscape, free of manga spine creases/black margins, and sized to a few MB (`magick in -strip -resize '3840>' -quality 82 out.jpg`).
- **Marketplace preview (`preview.png`)**: Must remain a real 16:9 desktop screenshot (≥1000 px wide) with multiple apps open showing the palette in use—never replace it with a bare wallpaper.

## Verify & apply

1. Validate palette keys, contrast, and background dimensions, then inspect the generated screenshot:
   ```bash
   omarchy agent look theme /home/mrk/.config/omarchy/themes/omarchy-blame-theme
   ```
   Done when `problems: none` and colors look balanced against the background.
2. Apply live (keep the current wallpaper when only tuning colors/T3 Code):
   ```bash
   OMARCHY_THEME_SKIP_BACKGROUND=1 omarchy theme set blame && omarchy-theme-set-t3code
   ```
   Use `omarchy theme set blame` when switching wallpapers or testing a full theme switch.
3. Update `README.md` (palette table or background list) if those change.
4. Keep the repository compliant with the [Omarchy Theme Marketplace guide](https://themes.omarchy.org/guide) (total repo well under 400 MB, all assets directly under `backgrounds/`, `mode = "dark"` in `colors.toml`).
