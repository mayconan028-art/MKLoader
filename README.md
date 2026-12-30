# MKLoader

**Plugin loader for Xbox 360 RGH** — DashLaunch only has 5 plugin slots, MKLoader
takes one slot and loads the rest from a list, so you can run more than 5 resident plugins.
Made by **Maycon Antonio** — Instagram [@mayc028](https://instagram.com/mayc028).

## What it does

- Loads up to **16 plugins** listed in `plugins.txt`, one by one,
  after the dashboard has settled
- **No required folder:** put `MKLoader.xex` in any folder you choose and keep
  `plugins.txt` next to it in that same folder. MKLoader finds its own folder at
  boot, reads the list from there and writes `MKLoader.log` in that same folder,
  wherever it is
- Your plugins can live wherever you want too — just write each one's real full
  path in `plugins.txt`. The example list comes with 5 disabled lines using
  `Hdd:\YourFolder\` as a placeholder: change them to your real paths and remove
  the `-` at the start of a line to turn it on
- A bad line or a failing plugin is skipped and logged — it does not stop the rest;
  duplicate lines are skipped; an empty or missing list loads nothing
- Proven on a real console loading a real plugin: [MKUSB](https://github.com/mayconan028-art/MKUSB)
  (phone over USB) running through MKLoader, used from the
  [MKZip](https://github.com/mayconan028-art/MKZip) Phone tab

## Install

1. Copy `MKLoader.xex` and `plugins.txt` together into any folder you choose,
   for example `Hdd:\YourFolder\` (only an example — any folder works, as long as
   the two files stay together).
2. Put MKLoader in a free slot in your `launch.ini`, under `[Plugins]`, pointing
   at the exact path you chose, for example:

   ```
   plugin2 = Hdd:\YourFolder\MKLoader.xex
   ```

3. Put your plugin `.xex` files wherever you want them, edit the `plugins.txt`
   next to `MKLoader.xex` with their real full paths and remove the `-` from each
   line you want ON, for example:

   ```
   Hdd:\YourFolder\MKUSB.xex
   ```

4. Reboot and wait about a minute on the dashboard. MKLoader waits 20 seconds,
   then loads the list one by one with a short pause between plugins.
   `MKLoader.log`, in the same folder as `MKLoader.xex`, shows what loaded and
   what failed.

Moving MKLoader later is fine: move `MKLoader.xex` and `plugins.txt` together
and update the `launch.ini` line — the log follows on its own.

## Safety

- Back up your `launch.ini` before installing, and keep the recovery USB drive from
  the release package handy (its `launch.ini` on the root of a FAT32 pendrive loads
  no plugins, so DashLaunch skips the HDD one if the console freezes at boot).
- Use one free slot; do not touch slots that already work for you.
- Never list a plugin that is already in your `launch.ini`, or it will load twice
  and may freeze the console.
- Many resident plugins can eat memory and fight each other. Add real plugins
  **one at a time** and test after each one.

## More from the same author

- [MKZip](https://github.com/mayconan028-art/MKZip) — file manager / extractor for Aurora
- [MKUSB](https://github.com/mayconan028-art/MKUSB) — phone over USB plugin, loads through MKLoader

## Credits

Made by **Maycon Antonio** — Instagram [@mayc028](https://instagram.com/mayc028).
Please do not redistribute this plugin as your own work.
