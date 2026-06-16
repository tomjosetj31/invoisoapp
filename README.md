# Invoiso — Landing Page

This folder contains the static landing page for **Invoiso**, hosted on GitHub Pages at:
**https://invoiso.co.in/**

---

## Linux Quick Install

The download page shows two terminal install options. Keep this README and the visible commands in `download.html` in sync when the install script changes.

### DEB package

Use this for Ubuntu 22.04 or 24.04:

```bash
curl -fsSL https://invoiso.co.in/install.sh | bash -s -- --deb
```

### AppImage

Use this for other Linux distributions or when a portable app is preferred:

```bash
curl -fsSL https://invoiso.co.in/install.sh | bash -s -- --appimage
```

The script fetches the latest GitHub release from `Anooppandikashala/invoiso`, selects the matching asset name, downloads it to `/tmp`, and either installs the DEB with `apt-get` or moves the AppImage to `~/Applications`.

---

## Building CSS

The pages link to minified CSS. After editing any source stylesheet, rebuild before committing:

```bash
npm install   # first time only
npm run build
```

`npm run build` regenerates three files (do not edit these by hand):

| Source (edit this)         | Output (committed, linked in HTML) |
| -------------------------- | ---------------------------------- |
| `tailwind-input.css`       | `tailwind.css`                     |
| `style.css`                | `style.min.css`                    |
| `styles-invoice-maker.css` | `styles-invoice-maker.min.css`     |

---