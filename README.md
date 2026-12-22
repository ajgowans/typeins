# Type-in programs for MiSTer

This collection brings magazine programs preserved by [Gaming Alexandria](https://www.gamingalexandria.com/wp/type-in-programs/) to MiSTer. Thanks to the authors and the volunteers who typed, translated, repaired and documented them. Each entry in [external_files.csv](external_files.csv) links to its original article for credits, commands and controls.

## Installing the database

Add this section to `/media/fat/downloader.ini` and run MiSTer Downloader or Update All. Existing subscribers already have the correct URL.

```ini
[ajgowans/typeins]
db_url = https://raw.githubusercontent.com/ajgowans/typeins/db/db.json.zip
```

## Collection

The [Internet Archive collection](https://archive.org/details/mister-typeins) contains **402 files from 342 articles** across 21 core folders (114 MiB installed). Downloader fetches individual files from the system ZIPs. Each folder below has a `Type-in Programs` directory under `games/`. Shared programs appear once. Multiple parts, translations and alternate media may appear separately.

The media formats have been checked against the cores. Individual programs still need testing on hardware. Some programs require a specific BIOS, BASIC cartridge, language ROM or memory expansion. Supply the required system software separately.

| Core and documentation | Articles | Files | Media | Loading notes |
|---|---:|---:|---|---|
| [Apple-II](https://github.com/MiSTer-devel/Apple-II_MiSTer/tree/fa5cec6e3b20499f1c813eb9f7eef6e8ac229543) | 10 | 10 | DO, DSK, WOZ | Mount a disk in Drive 1. Dragon Dungeon is a 40-track DO. Forbidden Games is the translated WOZ. |
| [BasicMasterJr](https://github.com/MiSTer-devel/BasicMasterJr_MiSTer/tree/7e49620fa5d4bbcae6f6f9629de410953f3cbbf2) | 2 | 2 | BMT | Mount BMT and use the tape name. Graphic OPA requires `CALL $E37E` before `LOAD OPA`. WILWESP loads as `WILWSP`. |
| [BasicMasterL3](https://github.com/MiSTer-devel/BasicMasterL3_MiSTer/tree/30aefc45610a62cd40b9a462ea5c8c4fa3bde83f) | 2 | 3 | L3 | Select Mark 5 for L3 tapes. MELHEN also lists S1. Load the Skating parts in sequence. |
| [C64](https://github.com/MiSTer-devel/C64_MiSTer/tree/ba3d7934d4e1720af0115244e34425f0e2e8f4b5) | 58 | 57 | D64, PRG, TAP | Mount D64 as drive 8 or load PRG. The Commodore MAX subfolder contains GALAMIN, which requires a MAX BASIC cartridge. |
| [COCO3](https://github.com/MiSTer-devel/CoCo3_MiSTer/tree/8b8cf72d1fb4de1d05345de8d5b92ec2d500fcd2) | 2 | 4 | CAS | Use Extended BASIC with no disk cartridge. Start The Crypt of Flodnar with kragnor.cas, then swap tapes as prompted. |
| [FM-7](https://github.com/MiSTer-devel/FM-7_MiSTer/tree/edf37e26673854c47e7ace5ce76052c04d1c1dec) | 9 | 10 | D77, T77 | Use T77 for the simplest load. Humming Ball needs FM-77AV. FM-8 mode requires its additional ROMs. |
| [JR100](https://github.com/MiSTer-devel/JR100_MiSTer/tree/23acb7016fc1e8f531b944fc03d88063ca3e806e) | 3 | 3 | CMT | Mount CMT, enter `LOAD`, choose Tape Play, then `RUN`. |
| [Marty](https://github.com/MiSTer-devel/Marty_MiSTer) | 1 | 1 | D77 | Tottaro-kun uses an FM Towns D77 disk and F-BASIC386 V2.1 L10. Test this combination on Marty. |
| [MSX](https://github.com/MiSTer-devel/MSX_MiSTer/tree/0aac8a51d36db9fb8ea3cf8cafa68131946982bb) | 53 | 62 | CAS, DSK | Use a Japanese machine with a floppy drive for DSK. For CAS, select file input and use `CLOAD` then `RUN`. |
| [NES](https://github.com/MiSTer-devel/NES_MiSTer) | 101 | 116 | NES | Standalone Family BASIC conversions only. Use the NES file picker. |
| [Pasopia7](https://github.com/MiSTer-devel/Pasopia7_MiSTer/tree/2fe7d00d611d340088ddb40adbadd226b61ab021) | 3 | 4 | WAV | Mount WAV under Tape. Start T-BASIC7 with zero drives and zero files, then use `CLOAD`. |
| [PC6001](https://github.com/MiSTer-devel/PC-6001_MiSTer/tree/0d72b6af7559994647ba1f756ee009083955fc82) | 9 | 9 | CAS, P6T | Select the named model and reset. Braces indicate mode and pages. Mattekure needs mkIISR in N66SR-BASIC mode. |
| [PC8001](https://github.com/MiSTer-devel/PC-8001_MiSTer/tree/e47b892716a8b541a9339f504df30bfd7818eba0) | 32 | 47 | CAS, D88, T88 | Use N or N80 mode as indicated by the article. Some programs need PCG-8100. Use Drive 1 for D88. |
| [PC8801](https://github.com/MiSTer-devel/PC88_MiSTer/tree/44d2f531037015aaf1802ac0214e326e57207724) | 4 | 4 | CMT, D88, T88 | Mount T88 or CMT under Tape and D88 in FDD0. Match the N or N88 BASIC mode to the program. |
| [SC3000](https://github.com/MiSTer-devel/SC3000_MiSTer/tree/fbe2a1c91b5674221d022d955d4d4b3a062b45dc) | 12 | 13 | WAV | Load the Level II or III BASIC cartridge named by the subfolder, mount WAV and type `LOAD` then `RUN`. |
| [SharpMZ](https://github.com/MiSTer-devel/SharpMZ_MiSTer/tree/67d5d92fdb9e1ed3b973e94c17d598b6dce7adb7) | 10 | 10 | MZT, QDF | Choose the model subfolder and load the required BASIC. Use Quick Disk for SPARROW and the Jocose John AUTO RUN record. |
| [SharpX1](https://github.com/MiSTer-devel/SharpX1_Mister/tree/f984e2a5417af4d18a91d53f65323761ac33cc9e) | 2 | 2 | D88, TAP | Use Drive A for Battle Baller. Satellite needs tape firmware, Hu-BASIC and graphics RAM. |
| [Sord M5](https://github.com/MiSTer-devel/SordM5_MiSTer/tree/1d12e87169da3a058b355169031af3ba9dc455ef) | 14 | 14 | CAS | Load a matching BASIC-I or BASIC-G cartridge first. Tomato Lander uses BASIC-I. Select Load Tape and use the article command. |
| [VIC20](https://github.com/MiSTer-devel/VIC20_MiSTer/tree/4386b362bf2ee31f5de432dc01f3302aa7fd502e) | 4 | 9 | PRG, TAP | Three VIC-1001 programs require two tapes each. Load part 1 before choosing part 2. |
| [X68000](https://github.com/MiSTer-devel/X68000_MiSTer/tree/4ed1454d6ae6e04249e46a5cfe269399f307c9cc) | 1 | 1 | XDF | Mount the XDF in FDD0. This is a music program. |
| [ZX81](https://github.com/MiSTer-devel/ZX81_MiSTer/tree/9b24af6d924f9032ddd4a7dee9cd52ba97d41bd2) | 10 | 21 | P | Select the P file, then use `LOAD ""`. Use a 16K expansion for the larger programs. |

### Updating an older installation

The current MSX core uses `games/MSX/Type-in Programs`. The old database used `games/MSX1/Type-in Programs`. Back up any modified disks before updating. The Sord M5 copy of Tomato Lander has been converted to a cassette image with a SORDM5 header.

### Coverage

The 22 December 2026 snapshot contains 368 distinct articles across 42 index headings. The 26 articles awaiting support or testing include 17 Family BASIC entries without a standalone NES image, six programs for systems without a confirmed core, one Apple II cassette, one ZX81 snapshot title and one PC-9801 disk.

The repository license applies to the project code. Original program rights remain with their respective authors.
