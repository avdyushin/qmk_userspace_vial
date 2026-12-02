# QMK Userspace

This repo contains my own keymaps for QMK/VIA/VIAL.


## Keyboards

* Drop + OLKB Preonic V3
  - 1u spaces Vial configuration
  - Custom keycodes added to Vial
  - Command key combination Left Ctrl + Right Ctrl
  - Caps Word activated by both Shifts + play sound
  - Added extra navigation layer
  - Backlight color per layer
* Franky36
  - Aligned layout with Preonic
  - Added `*.vil` file with required combos
* CIDOO QK61 V2
  - Added extra navigation layer
  - Caps Word activated by both Shifts
  - Via keymap has to build specific [QMK fork](https://github.com/carlosedp/qmk_firmware)

## Usage examples

> [!WARNING]
> Vial keymap has to be build from [vial-qmk](https://github.com/vial-kb/vial-qmk).

- Make QMK home point to Vial's repo: `qmk config user.qmk_home="$(realpath vial-qmk)"` if needed
- Add QMK userspace: `qmk config user.overlay_dir="$(realpath qmk_userspace_vial)"`
- Flash Preonic: `qmk flash -kb preonic/rev3_drop -km vial`, press Lower + Raise + Q to enter DFU mode
- Build QK61 firmware: `qmk compile -kb cidoo/qk61/v2 -km via`, press Esc and plug in keyboard, then drag and drop `*.bin` firmware into mass storage drive
