# ZMK config for the TOTEM split keyboard

[Hardware files & build guide](https://github.com/GEIGEIGEIST/totem) &nbsp;·&nbsp;
[ZMK firmware](https://zmk.dev/) &nbsp;·&nbsp;
[ZMK Studio](https://zmk.studio/)

TOTEM is a 38-key column-staggered wireless split keyboard powered by two
[Seeed XIAO BLE](https://wiki.seeedstudio.com/XIAO_BLE/) (nRF52840) controllers,
with an XIAO BLE USB dongle as the central.

---

## Layout — Miryoku QWERTY

This config uses [Miryoku](https://github.com/manna-harbour/miryoku), an ergonomic
layer system designed for keyboards with 3x5 + 3-thumb keys per hand.

Variant options used:
- **Alphas:** QWERTY
- **Nav:** Default (`caps_word LEFT DOWN UP RIGHT` on home row)
- **Clipboard:** Default CUA (`Ctrl+Z`, `Ctrl+X`, `Ctrl+C`, `Ctrl+V`, `K_AGAIN`)

### Home-row mods (GACS order)

Hold a home-row key to activate a modifier instead of tapping the letter.

| Finger | Left key | Modifier       | Right key | Modifier |
| ------ | -------- | -------------- | --------- | -------- |
| Pinkie | `A`      | `LGUI` (Super) | `'`       | `RGUI`   |
| Ring   | `S`      | `LALT`         | `L`       | `RALT`   |
| Middle | `D`      | `LCTRL`        | `K`       | `RCTRL`  |
| Index  | `F`      | `LSHFT`        | `J`       | `RSHFT`  |

`RALT` is available via the home-row mod on `L` (hold `L` → Right Alt).

### Thumb keys

```
Left:   [Esc/Media]  [Space/Nav]  [Tab/Mouse]
Right:  [Enter/Sym]  [Bksp/Num]   [Del/Fun]
```

Tap for the primary key, hold to activate the named layer.

### Layers

| #   | Name         | Thumb to activate | Purpose                                         |
| --- | ------------ | ----------------- | ----------------------------------------------- |
| 0   | **Base**     | --                | QWERTY + home-row mods                          |
| 1 | **Nav** | Hold `Space` | Arrows, caps_word, Home/End/PgUp/PgDn, clipboard |
| 2 | **Mouse** | Hold `Tab` | Mouse move, scroll (4-way), MB1/MB2/MB3 |
| 3   | **Media**    | Hold `Esc`        | Vol, prev/next, BT profiles, OUT_TOG, BT_CLR    |
| 4   | **Num**      | Hold `Bksp`       | Number pad + operators                          |
| 5   | **Sym**      | Hold `Enter`      | Shifted symbols `{}[]()` etc.                   |
| 6   | **Fun**      | Hold `Del`        | F-keys, Print Screen, `studio_unlock`           |
| 7-9 | _(reserved)_ | --                | Extra layers available in ZMK Studio            |

### LED indicators

The dongle's XIAO BLE onboard RGB LED shows host lock states using ZMK's HID
indicator support:

| LED   | Indicator   |
| ----- | ----------- |
| Red   | Caps Lock   |
| Green | Num Lock    |
| Blue  | Scroll Lock |

If you connect the dongle over Bluetooth and indicators do not appear after
flashing, remove the keyboard from the host and pair it again so the host
refreshes its cached HID report descriptor.

---

## ZMK Studio

This firmware supports **[ZMK Studio](https://zmk.studio/)** -- a live keymap
editor that lets you remap keys without reflashing.

**To unlock Studio:** hold `Del` (right outer thumb) to enter the Fun layer,
then press `&studio_unlock` (right inner bottom row of Fun layer).

**Connection:**

- **USB:** plug in the dongle, open [zmk.studio](https://zmk.studio/) in Chrome/Edge.
- **BLE (Linux only):** connect wirelessly to the dongle via the Chrome/Edge web app or native Linux app.

> **Note:** Once you save changes in Studio, edits to `totem.keymap` won't apply
> until you do **"Restore Stock Settings"** in Studio.
> The 3 reserved layers (7-9) can be enabled and populated entirely within Studio.

---

## Repository structure

```
build.yaml                              # Build matrix for GitHub Actions
boards/shields/totem/
  Kconfig.shield                        # Required shield discovery; defines SHIELD_TOTEM_*
  totem.zmk.yml                         # Shield metadata (features: keys, studio)
  totem.dtsi                            # Shared matrix transform, kscan rows, physical layout
  totem_battery.dtsi                    # Half charger status (P0.17)
  totem_dongle.overlay                  # Dongle: mock kscan, Studio layout keys, LEDs
  totem_left.overlay                    # Left half GPIO pins
  totem_right.overlay                   # Right half GPIO pins (mirrored)
config/
  west.yml                              # ZMK manifest (pins wlo2 fork for battery reporting)
  totem.keymap                          # Miryoku QWERTY keymap (shared by left/right/dongle)
  totem.conf                            # Shared settings: split, sleep, experimental BLE
  totem_dongle.conf                     # Dongle settings: central, battery proxy, USB HID, Studio
zephyr/
  module.yml                            # Zephyr module (board_root: .)
.github/workflows/build.yml             # CI: builds firmware on every push
```

---

## Flashing firmware

1. Push your changes -- GitHub Actions builds firmware automatically.
2. Go to the **Actions** tab and download the latest `firmware.zip`.
3. **Dongle:** double-press reset, drag `totem_dongle-*.uf2` onto the drive.
4. **Left half:** double-press reset, drag `totem_left-*.uf2` onto the drive.
5. **Right half:** double-press reset, drag `totem_right-*.uf2` onto the drive.
6. Flash `settings_reset-*.uf2` to every controller to clear BLE bonds if needed, then reflash the normal firmware.

## Useful links

- [ZMK docs](https://zmk.dev/docs)
- [ZMK keycodes](https://zmk.dev/docs/codes)
- [Miryoku reference](https://github.com/manna-harbour/miryoku/tree/master/docs/reference)
- [ZMK Studio](https://zmk.studio/)
- [TOTEM hardware](https://github.com/GEIGEIGEIST/totem)
