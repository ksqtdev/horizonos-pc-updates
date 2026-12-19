# HorizonOS for ETAs: updates / LineageOS for PCs

This repository is where an installed LineageOS for PCs finds its updates. The **System updates** app
(Settings > System > System update) reads `updates.json` from here, compares it with the system that is
running, and offers what is newer.

## How updating works

There are two kinds of download, both a single `.tar` file signed by the project:

- **Updates** replace the whole system, its kernel and its boot files. They are published on SourceForge
  ([capivaos/OTA](https://sourceforge.net/projects/capivaos/files/OTA/)), one file per edition: with Google
  services (`gapps`) or with microG (`microg`).
- **Patches** are small fixes for one specific version, usually for a reported issue. They are published as
  releases of this repository. A patch only applies to the version it was made for, and an update removes
  all patches (their fixes are part of the next version).

To update:

1. Open **Settings > System > System update** (or the **System updates** app).
2. Tap **Check for updates**. The app downloads the file and checks its size and checksum. You can also
   download the file yourself and use **Install from a file**.
3. The app checks the file's signature, then prepares the new system next to the current one. Your apps,
   files and accounts are not touched.
4. Restart. While the computer starts, a screen with the capybara says the system is being updated. This
   takes a few seconds.

If something goes wrong after an update, pick **previous system** in the boot menu (under the LineageOS
entry's more options): it starts the version you had before, with its own kernel. The previous version is
kept until the next update.

A patch is applied the same way (Patches > Apply a patch, or Check for updates). If any patch fails to load
at boot, none of them is used and the system starts as it was, without them. Patches can be removed from the
same screen.

## Changelog

### 20261219

- **Türkçe dil desteği**: Çoğu uygulama türkçeye çevirildi.
- **Ayarlar**: Sayfaların değerleri ve kaynakları değiştirildi.
- **4 Sensörlü Dokunmatik**: Pardus Kaynak kodundan OtdTouch.ko ve diğer dokunmatik sürücüleri kernele ve sisteme entegre edildi. (DENEYSEL)

### 20261214

- **BootLog Modifiyesi**: BootLog başlamadan önce önyükleme animasyonu oynatılır.
- **Dokunmatik**: Dokunmatik ekranlar için bir otomatik başlatma scripti eklenildi.
- **GRUB değerleri**: Değerler LineageOS dan HorizonOS'a çevirildi
- **Yeni uygulamalar**:
  - EBA
  - Chrome

## For maintainers

`updates.json`:

```json
{
  "format": 1,
  "updates": {
    "gapps": {"version": "20261127-1218", "build": "1795794498", "url": "https://...", "size": 0, "sha256": "..."}
  },
  "patches": [
    {"name": "two-screens", "version": "20261128-0900", "build": "1795794498",
     "description": "Smoother with two screens", "url": "https://github.com/.../releases/download/...",
     "size": 0, "sha256": "..."}
  ]
}
```

- `updates`: the latest update of each edition (`gapps`, `microg`, `none`). `build` is the new system's
  `ro.system.build.date.utc`: the app offers it when it is newer than the running system's and `url` is set.
- `patches`: fixes for one build (`build`), as release assets of this repository. The app offers the ones
  for the running build that are not applied yet.
- `addons`: optional add-ons (an `addon.zip` made by `make_addon.py`: `addon.img` and `addon.json`), published
  on SourceForge ([capivaos/addon](https://sourceforge.net/projects/capivaos/files/addon/)). After **Check for
  updates** the app lists the ones that are not installed, or installed with an older `version`, and installs
  them from there. Each entry:
  - `name`: the same as `name` in the zip's `addon.json` (the app matches installed add-ons by it);
  - `title` and `description`: a text, or an object per language (`{"en": "...", "pt": "..."}`; the app falls
    back to `en`);
  - `version`: the zip's `addon.json` `version`, compared piece by piece (`1.10` is newer than `1.9`). An
    installed add-on with no version is never offered an update;
  - `url`, `size`, `sha256`: the zip on SourceForge, as for updates;
  - `android` (`17`) and `arch` (`x86_64`): informational, pc-installd checks them again in `addon.json`;
  - `flavors`: optional, `["gapps"]`, `["microg"]` or both; the add-on is shown only on those editions
    (leave it out for every edition).
  Add-ons are not signed: the app checks `size` and `sha256` against this list, so only list files you made.
  Example:

  ```json
  "addons": [
    {
      "name": "example",
      "title": {"en": "Example", "pt": "Exemplo"},
      "description": {"en": "What it adds, in one line.", "pt": "O que ele adiciona, em uma linha."},
      "version": "1.0",
      "url": "https://sourceforge.net/projects/capivaos/files/addon/example-1.0.zip/download",
      "size": 12345678,
      "sha256": "<sha256 of the zip>",
      "android": 17,
      "arch": "x86_64",
      "flavors": ["gapps", "microg"]
    }
  ]
  ```
- `size` and `sha256` are the package file's. The package itself is signed and checked again when applied;
  this list only says where to find it.

`tools/publish_update.sh PACKAGE.tar` (in the build machine's tools) uploads an update to SourceForge and
updates this list.
`tools/publish_addon.sh ADDON.zip [--flavors gapps,microg]` does the same for an add-on: it reads `addon.json`
(`name`, `title`, `version`, optional `description`) from the zip, uploads it to `capivaos/addon` and adds or
replaces its entry in `addons`. The package format is described in the device tree,
[`docs/UPDATES.md`](https://github.com/mateusseiboth/android_device_pc_x86_64/blob/lineage-24.0/docs/UPDATES.md).
Add each published version to the changelog above.

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Mateus Seiboth. Third-party code keeps its own
license (see Credits).
