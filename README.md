# centrex-desktop-gnome

GNOME desktop layer for CentrexOS. Provides gsettings overrides, extension configuration, default application associations, and a curated package list. Configuration-only — no packages are installed from this module directly.

---

## Structure

```
desktop-gnome/
├── gsettings/
│   └── centrex.gschema.override    All GNOME defaults in one override file
├── extensions/
│   └── extensions.list             Curated GNOME Shell extension list
├── packages/
│   └── packages.list               apt/dnf/flatpak package list for the GNOME desktop
├── defaults/
│   └── default-apps                XDG MIME default application associations
└── branding/                       (reserved for GDM theme)
```

---

## gsettings Overrides

`gsettings/centrex.gschema.override` is installed to `/usr/share/glib-2.0/schemas/30_centrexos.gschema.override`. It sets all CentrexOS defaults in one file.

Key settings:

| Setting | Value |
|---|---|
| `color-scheme` | `prefer-dark` |
| `gtk-theme` | `adw-gtk3-dark` |
| `icon-theme` | `Papirus-Dark` |
| `font-name` | `Noto Sans 11` |
| `clock-show-weekday` | `true` |
| `night-light-enabled` | `true` |
| `report-technical-problems` | `false` |
| Dash-to-Dock position | Bottom, 44px icons, auto-hide |

### Applying

```sh
sudo cp gsettings/centrex.gschema.override \
    /usr/share/glib-2.0/schemas/30_centrexos.gschema.override
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/

# Verify one setting
gsettings get org.gnome.desktop.interface color-scheme
```

---

## Extensions

`extensions/extensions.list` lists the curated set of GNOME Shell extensions with their UUID, source, and description.

| Extension | Purpose |
|---|---|
| `appindicatorsupport@...` | System tray / app indicators |
| `dash-to-dock@...` | Customisable dock |
| `blur-my-shell@...` | Shell background blur effects |
| `user-theme@...` | Load shell themes from user directory |
| `Resource_Monitor@...` | CPU/RAM/disk in the top bar |
| `clipboard-indicator@...` | Clipboard history |
| `nightthemeswitcher@...` | Auto theme switch with night light |

---

## Package List

`packages/packages.list` maps each GNOME component to its apt, dnf, and Flatpak names (tab-separated, three columns). Used by the installer to determine what to install for a GNOME desktop.

---

## Default Applications

`defaults/default-apps` is an XDG `mimeapps.list`-compatible file that maps MIME types to default application desktop IDs:

- Web: Firefox
- Email: Thunderbird
- Files: Nautilus
- Images: GNOME Image Viewer (eog)
- Video: Totem
- Archives: File Roller
- PDF: Evince
- Text: gedit

### Applying

```sh
cp defaults/default-apps ~/.config/mimeapps.list
```

Or system-wide:

```sh
sudo cp defaults/default-apps /etc/xdg/mimeapps.list
```
