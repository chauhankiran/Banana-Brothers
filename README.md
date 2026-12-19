# Banana Brothers

Banana Brothers is a colorful 2.5D icon theme for GNU/Linux. The [v0.1.0 release](https://github.com/chauhankiran/Banana-Brothers/releases/tag/v0.1.0) focuses on LXQt and PCManFM-Qt. It includes folders, file-manager controls, application launchers and menu categories, session actions, and tray indicators for volume, battery, Wi-Fi, Bluetooth, and notifications.

![PCManFM-Qt with Banana Brothers icons in the toolbar, location bar, and Places sidebar](docs/pcmanfm-preview.png)

## Install

Install the Papirus icon theme through your distribution first. Banana Brothers inherits Papirus for icons it does not yet cover.

Clone this repository or extract the release archive. From the repository or extracted archive root, run:

```sh
theme_dir="${XDG_DATA_HOME:-$HOME/.local/share}/icons/Banana-Brothers"
mkdir -p "$theme_dir"
cp -a index.theme scalable "$theme_dir/"
```

Use an archive extractor that preserves symlinks. The icon aliases rely on them, and the install command preserves them.

In LXQt, open **Preferences → LXQt Settings → Appearance → Icon Theme**, select **Banana Brothers**, and apply. If an already-open window shows an older icon, check again in a fresh session or reapply the icon theme in Appearance.

The icons were created with AI assistance.

## Artwork license

The icon artwork in `scalable/` is licensed under the [GNU General Public License, version 3](LICENSE).
