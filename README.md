# AP Hotel ERP — releases

Signed Windows installers for **AP Hotel & Restaurant ERP**. This repository holds release files
only; the source code is private.

Installed copies update themselves from here: **Settings → Application Updates** (admin, on the
hotel server PC). Every release contains:

| File | Purpose |
|---|---|
| `APHotelERP-Setup-<version>.exe` | Windows installer |
| `APHotelERP-Setup-<version>.exe.blockmap`, `latest.yml` | used by the in-app updater |
| `release-manifest.json` + `.sig` | version, notes and SHA-512, signed with the AP Hotel release key — the app installs nothing that fails this check |

**Offline / USB update:** download every file of a release into one folder, copy it to the hotel
PC, then Application Updates → *Install from USB folder*.

Hotel data is never stored in the application folder and is never changed by an installer; a
verified backup is taken before every update.
