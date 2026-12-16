# patched-firmwares

A directory of firmware binaries patched to remove artificial restrictions, along with
ready-to-install packages (.deb / .rpm) for each. One folder per device, named after the
controller/device it targets.

Each entry contains:

- `firmware/` — the patched firmware binary (standalone, for manual flashing)
- `packages/` — installable distro packages containing the patched firmware + vendor flashing tools
- a per-folder `README.md` with a details table: what was patched, where, checksums, and caveats

> Firmware binaries remain the property of their respective vendors. Patches here only
> remove device-side restrictions; no proprietary code is redistributed beyond what the
> vendor shipped in its own update packages. Use at your own risk — flashing firmware can
> brick a device if interrupted.

## Index

| Folder | Device / controller | Vendor | Original version | Patch | Date added |
|---|---|---|---|---|---|
| [hp-smartarray-p410-family](hp-smartarray-p410-family/) | HP Smart Array P212, P410, P410i, P411, P711m, P712m, P812 | HP | 6.64 (CP027483, 2015-07) | Accept SAS HDD + SAS SSD in the same array (set_cfg mix-class check) | 2026-12-16 |

## Adding a new entry

1. Create a folder named after the controller/device (lowercase, e.g. `dell-perc-h710p/`).
2. Put the patched binary in `firmware/` and the packages in `packages/`.
3. Add a `README.md` in the folder with a details table (see any existing entry).
4. Add a row to the index table above.

Every entry should record: source package and version, exact bytes/locations changed,
checksums (MD5 + SHA-256) of the patched files, and how the patch was verified.
