# IPFire Dark Mode Theme

[![IPFire](https://img.shields.io/badge/IPFire-2.29%20Core%20Update%20207-ff2e52)](https://www.ipfire.org/)
[![Release](https://img.shields.io/github/v/release/dealerweb/ipfire-darkmode-theme)](https://github.com/dealerweb/ipfire-darkmode-theme/releases/latest)
[![License](https://img.shields.io/github/license/dealerweb/ipfire-darkmode-theme)](LICENSE)

**A modern dark mode for the web interface of the IPFire firewall** - one `style.css` that replaces the stylesheet of
the classic web interface (WUI) of IPFire 2.29. No add-on and no change to any page: copy one file, reload the page.

![Firewall rules in the dark theme](screenshots/firewall.png)

- **Dark from top to bottom:** header, menu with its drop-downs, boxes, tables, forms, buttons, error and warning
  boxes, graphs and footer.
- **Calm zone colours:** green, red, blue, orange, OpenVPN, IPsec and WireGuard in muted tones - also where the pages
  write the colours into their HTML (`bgcolor`, inline styles, `<font color>`).
- **New icons across the whole web interface:** the old GIF and PNG icons, drawn for a white background, are replaced
  by Font Awesome Free icons - edit, copy, delete, move, start and stop, download, upload, info and more. Every icon
  keeps the size of the image it replaces, so no layout moves.
- **Readable states:** the on/off images of the firewall rules look like real checkboxes, the percentage bars of the
  disk usage are dark tracks, the required-field star is visible.
- **CSS only:** not a single CGI script is changed.

## Screenshots

| Main page | Backup |
|---|---|
| ![Main page](screenshots/home.png) | ![Backup](screenshots/backup.png) |

All names and addresses in the screenshots are made up.

## Compatibility

- Made for **IPFire 2.29 Core Update 207** with the classic web interface; the stylesheet follows the original of
  Core Update 207 section by section.
- A Core Update puts IPFire's own stylesheet back: copy the theme again after every update.
- The redesigned web interface on IPFire's `master` branch brings its own light and dark theme; this stylesheet is not
  meant for it.
- Current browsers: Chrome and Edge 120+, Firefox 117+, Safari 17.2+ (the icon section uses CSS nesting).

## Installation

The theme replaces one file on the firewall:

```
/srv/web/ipfire/html/themes/ipfire/include/css/style.css
```

SSH access has to be enabled under *System > SSH Access*; IPFire's SSH server listens on port 222 unless you changed
it.

1. Keep the original, on the firewall:

   ```sh
   cp /srv/web/ipfire/html/themes/ipfire/include/css/style.css /root/style.css.orig
   ```

2. Copy the theme from your computer:

   ```sh
   scp -P 222 style.css root@ipfire.localdomain:/srv/web/ipfire/html/themes/ipfire/include/css/style.css
   ```

3. Reload the web interface with Ctrl+F5: the pages always load the stylesheet under the same address, so the browser
   may still show the cached original.

To go back, copy the original over the theme - or wait for the next Core Update, which does the same:

```sh
cp /root/style.css.orig /srv/web/ipfire/html/themes/ipfire/include/css/style.css
```

## How it works

- **Colours** live in custom properties at the top of the file (`--color-bg`, `--color-surface`, `--color-primary`,
  the zone colours, ...): change them there to tune the theme.
- **Hardcoded colours** of the pages are found by attribute selectors such as
  `[style*="background-color: #339933" i]` and swapped with `!important`, the only way to beat an inline style.
- **Icons:** each old image is found by its file name, its own picture is pushed out by its padding, and an SVG icon is
  drawn in its place as a CSS mask, so colour and hover come from the stylesheet.
- **Graphs** are drawn by the firewall on white; a CSS filter turns them dark and keeps the hue of their lines.

## License

- The stylesheet is based on the stylesheet of [IPFire](https://www.ipfire.org/) (Copyright IPFire Team) and is
  released, like IPFire, under the [GNU General Public License v3.0 or later](LICENSE).
- Icons: [Font Awesome Free](https://fontawesome.com) 6.7.2 by Fonticons, Inc., under
  [CC BY 4.0](https://fontawesome.com/license/free).

This is an independent project, not affiliated with or endorsed by the IPFire Project.

## Deutsch

Ein moderner Darkmode für die Weboberfläche der Firewall IPFire: eine `style.css`, die das Stylesheet der klassischen
Oberfläche von IPFire 2.29 ersetzt, gebaut für Core-Update 207. Dunkle Oberfläche, gedämpfte Zonenfarben und neue
Icons in der ganzen Oberfläche, nur per CSS. Datei nach `/srv/web/ipfire/html/themes/ipfire/include/css/style.css`
kopieren (vorher das Original sichern) und die Seite mit Strg+F5 neu laden. Ein Core-Update überschreibt die Datei,
danach einfach erneut einspielen.
