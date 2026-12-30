<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/docs/images/TOTEM_logo_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="/docs/images/TOTEM_logo_bright.svg">
  <img alt="TOTEM logo font" src="/docs/images/TOTEM_logo_bright.svg">
</picture>

# ZMK CONFIG FOR THE TOTEM SPLIT KEYBOARD

[Here](https://github.com/GEIGEIGEIST/totem) you can find the hardware files and build guide.\
[Here](https://github.com/GEIGEIGEIST/qmk-config-totem) you can find the QMK config for the TOTEM.

TOTEM is a 38 key column-staggered split keyboard running [ZMK](https://zmk.dev/) or [QMK](https://docs.qmk.fm/). It's meant to be used with a SEEED XIAO BLE or RP2040.


![TOTEM layout](/docs/images/TOTEM_layout.svg)



## HOW TO USE

- fork this repo
- `git clone` your repo, to create a local copy on your PC (you can use the [command line](https://www.atlassian.com/git/tutorials) or [github desktop](https://desktop.github.com/))
- adjust the totem.keymap file (find all the keycodes on [the zmk docs pages](https://zmk.dev/docs/codes/))
- `git push` your repo to your fork
- on the GitHub page of your fork navigate to "Actions"
- scroll down and unzip the `firmware.zip` archive that contains the latest firmware
- connect the left half of the TOTEM to your PC, press reset twice
- the keyboard should now appear as a mass storage device
- drag'n'drop the `totem_left-xiao_ble-zmk.uf2` file from the archive onto the storage device
- repeat this process with the right half and the `totem_right-xiao_ble-zmk.uf2` file.

## ZMK STUDIO

The left-half firmware enables ZMK Studio over USB. After flashing the new firmware,
connect the left half by USB and open [ZMK Studio](https://zmk.studio/) in Chrome or Edge.
Editing is always unlocked. If USB is not the selected output, hold the left Tab/NAV
thumb key and the right Space thumb key to enter ADJ, then press the left top-row T
position to select USB output.

Studio can change key assignments and layer names while the keyboard is running.
The physical layout, new combos and new behaviors still require editing the firmware.
Once you save changes in Studio, later `.keymap` edits require **Restore Stock Settings**
in Studio to take effect on the keyboard.

The base-layer N key is a hold-tap: tap for `n`, hold for Right Alt + N (`ñ` with
Windows US International). SYM + N sends the same shortcut without a hold. The
keypad `1` is on the left Enter thumb while SYM is held. If the N hold-tap feels
slow, replace its binding with a plain `N` key in Studio. Changing the hold-tap
timing itself requires editing `config/totem.keymap` and rebuilding the firmware.

On ADJ (hold NAV and the right Space thumb), the right-hand F keys follow the
number cluster: F7-F9 above F4-F6 above F1-F3, with F12/F11/F10 beside them.
F1 is also on the left Enter thumb, matching the `1` location on SYM. The
far-right top-row P position selects Bluetooth output; left top-row T selects USB.

NAV + C opens the Windows screen snipping tool (Win + Shift + S), reachable
with the left hand while the right hand stays on the mouse.

## BLUETOOTH

The firmware uses +8 dBm radio transmit power to help weak host or split-half links.
The build also includes a `settings_reset` image for recovering broken pairings.
Flashing that image clears stored Bluetooth pairings and other settings; use it only
when necessary, then flash normal firmware to both halves and pair again.

The left/central build fetches the right/peripheral battery level and exposes
both levels over Bluetooth. Windows may still show only the left battery in its
standard settings. A compatible app such as
[ZMK Battery Center](https://github.com/kot149/zmk-battery-center) can display
both while the keyboard is connected by Bluetooth. After building, only the left
half needs its new firmware for this setting.
