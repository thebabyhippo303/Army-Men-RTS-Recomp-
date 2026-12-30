# Provenance

## Game input (not in this repository)

- Army Men : RTS, GameCube `GARE5H`, SHA-256 of `main.dol`: `e6d2cdf337b09ae067c679df788c8850eba8b1a934bc57d3f0c91db1c0ece7db`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.2

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `army-men-rts-gare5h-linux-x86_64.run` | `96afc53349a8ad4d79c5b8fafd74ba7ca0ce2ca7865c17fab4b8f4684580bb15` |
| Windows x64 | `army-men-rts-gare5h-windows-x86_64.exe` | `590b4e060197b64e068ca8b94c81798adba4b72faa4553c42fda3297cf1dd1d4` |
| Android arm64 | `army-men-rts-gare5h-android-arm64.apk` | `45b69bac9fc4e44a39f26254de120cffaf12a0834ee78b780f86ae27d7b53730` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.24` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
