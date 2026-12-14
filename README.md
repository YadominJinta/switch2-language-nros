# Switch 2 Language

Place `switch2-language.nro` in `sdmc:/switch/` and launch it from hbmenu.
One menu covers all 18 languages. The current language is selected on startup
when recognized. Opening the menu does not change any settings.

- Use the D-pad or a stick to select a language, then press A to apply.
- Press + to exit without applying.
- Alternatively, tap a language, then tap Apply or Exit. Controller input was
  unreliable on earlier kaiHEN setups. Both input paths need hardware testing.

The app writes through `setsysSetLanguageCode` and checks the result with
`setGetLanguageCode`. A matching readback shows a success screen with the
verified language. Selecting the current language shows a no-change message
without writing. Press + or tap Exit to close either screen. Errors stay on
the menu for retry.
Reboot to check persistence. Select Japanese (ja) to switch back.

## Build

Run `make` in the project root from a devkitPro shell with devkitA64 and
libounce installed. The Makefile uses libounce's `switch2_rules` and
`switch.specs` for the Switch 2 OUN0 platform marker.

## Credits

Idea and reference implementation: [hrvtuirvw/switch2-language-experiment](https://github.com/hrvtuirvw/switch2-language-experiment).
Its console runs, the MakeLanguageCode table, and the region/language readbacks are what this
project builds on. The language codes here were confirmed against that reference.

Entry chain: [pepsipu/ns2jb](https://github.com/pepsipu/ns2jb).
Switch 2 devkit: [ouncebrew/ounce-devkit](https://github.com/ouncebrew/ounce-devkit) and [ouncebrew/libounce](https://github.com/ouncebrew/libounce).
