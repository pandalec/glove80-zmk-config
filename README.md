# Glove80 ZMK Config

Custom firmware for the MoErgo Glove80: the "Custom hjkl Glorious QWERTY v52"
layout from the Glove80 Layout Editor, plus Raw HID support so a host app
([MoergoLayerViz](https://github.com/ovandongen/moergo-layer-viz) or
KeyPeek) can show a live on-screen overlay of the active layer and keypresses.

## Building

GitHub Actions builds the firmware (west toolchain, pinned in
`config/west.yml`):

1. Push (or run the **Build** workflow manually — pushes do not trigger it
   automatically on this fork).
2. Download the `glove80-combined.uf2` artifact from the run.
   `fallback-perkey-rgb-v52.uf2` is the last known-good Layout Editor build
   (per-key RGB, no overlay) kept locally as a fallback.

The combined file contains both halves; each bootloader only accepts its own
image, so the same file can be copied to both halves.

## Flashing

Put each half in bootloader mode (hold its top-left key while plugging USB)
and copy the file to the mounted drive, or:

    ~/.dotfiles/.scripts/glove80-flash <path/to/glove80-combined.uf2>

## Layout

The keymap lives in `config/glove80.keymap` (regenerate by exporting from the
Layout Editor). `glove80_lh.keymap` / `glove80_rh.keymap` are symlinks the
west build expects; `config/glove80_lh.conf` / `config/glove80_rh.conf` hold
per-half Kconfig (Raw HID + layer reporting on the central/left half only,
pointing on both). If a new editor export gets a new UUID, update
`CONFIG_HID_VIZ_CONFIG_ID` in `config/glove80_lh.conf` to match.
