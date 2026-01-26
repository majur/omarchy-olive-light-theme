# 🫒 Olive Light

A clean, modern light theme with a refreshing olive/green palette and subtle glassmorphism for a cohesive, focused desktop experience.

**Features:**

* **Light Theme:** Comfortable on the eyes with a warm, light background.
* **Glassmorphism:** Elegant, semi-transparent blur across all windows.
* **Fluid Animations:** Smooth, responsive transitions for a modern feel.
* **Custom Island Style Waybar:** Distinct pill-shaped modules, giving a clean and modern "dynamic island" aesthetic.

---

## Quick Install

```bash
omarchy-theme-install https://github.com/YOUR_USERNAME/omarchy-olive-light-theme
```

## Olive Light Waybar Installation

To install the **Olive Light Waybar**, run the following commands in your terminal:

```bash
# Backup existing Waybar config
mkdir -p ~/Documents/default-waybar
[ -d ~/.config/waybar ] && mv ~/.config/waybar ~/Documents/default-waybar

# Copy Olive Light Waybar files
mkdir -p ~/.config/waybar
cp ~/.config/omarchy/themes/olive-light/waybar/config.jsonc ~/.config/waybar/
cp ~/.config/omarchy/themes/olive-light/waybar/style.css ~/.config/waybar/

# Restart Waybar
omarchy-restart-waybar
```

---

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#f5f5f0` | Main background |
| Foreground | `#4d4d4d` | Primary text |
| Green (Primary) | `#639440` | Accents, strings |
| Yellow/Gold | `#c09950` | Warnings, highlights |
| Blue | `#4181b6` | Links, info |
| Red | `#be535b` | Errors, critical |
| Magenta | `#bb50d1` | Keywords |
| Cyan | `#3d8c96` | Special elements |
| Orange | `#c08145` | Constants, numbers |

---

## Screenshots

<!-- Add your screenshots here -->
