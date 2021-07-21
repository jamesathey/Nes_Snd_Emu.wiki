# Road to Version 1.0

1.0 should be an accurate NES/Famicom sound library with full support for all music-related expansion audio chips. The accuracy should be provable and measurable as much as possible. An emulator or NSF player should be able to trust that Nes_Snd_Emu meets all of their needs.

## Features

Test suite
* [ ] integrate with a C++, command-line driven, GUI-less, simple, freely-available NES emulator to drive tests
* [ ] WAV output instead of live output
* [ ] Run faster than real-time
* [ ] [APU test ROMs](http://wiki.nesdev.com/w/index.php/Emulator_tests#APU_Tests)

Passes build / CI on all platforms:
* [ ] Win32
* [ ] Win64
* [ ] macOS x86_64
* [ ] macOS M1
* [ ] Linux x86_64

Accuracy updates (check against latest documentation on NESDev Wiki)
* [ ] 2A03
* [ ] FDS
* [ ] MMC5
* [ ] Namco 163
* [ ] Sunsoft 5B
* [ ] VRC6
* [X] VRC7

Save state functionality
* [ ] 2A03
* [ ] FDS
* [ ] MMC5
* [ ] Namco 163
* [ ] Sunsoft 5B
* [ ] VRC6
* [ ] VRC7

## Post 1.0

* [ ] Revisit Stereo support

ADPCM sound chips:
* [ ] NEC µPD7755C
* [ ] NEC µPD7756C
* [ ] Mitsubishi M50805