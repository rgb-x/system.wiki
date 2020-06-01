# English

Add new systems/cores/paths: SAMBA (rgbux-emulationstation) and edit `es_systems.cfg`

* The **Standalone** emulators could be need configure on Desktop: **Quit EmulationStation** and desktop starts...

:warning: **_Please check the extension of all your roms are in LOWERCASE to avoid problems_**

# Spanish

Si quieres añadir nuevos emuladores o sistemas es tan sencillo como editar el fichero `es_systems.cfg` desde la carpeta remota de **rgbux-emulationstation** y añadir el nuevo path a **rgbux-systems**

* Los emuladores **Standalone** (independientes de RA) pueden necesitar que se configuren sus opciones o controles independientemente. Pulsa en **Quit EmulationStation** y el escritorio se iniciará...

:warning: **_Comprueba que tus extensiones están en minúscula para evitar posibles problemas_**

# Systems
- [3DO (RA)](#3do-ra)
- [Atari-2600 (RA)](#atari-2600-ra)
- [Atari-7800 (RA)](#atari-7800-ra)
- [Atari-Jaguar (RA)](#atari-jaguar-ra)
- [Amiga (RA)](#amiga-ra)
- [Amstrad CPC (RA)](#amstrad-cpc-ra)
- [Arcade PC (wine) :factory_worker:](#arcade-pc-wine-factory_worker)
- [Atomiswave / Naomi (RA/Standalone) :red_circle:](#atomiswave--naomi-rastandalone-red_circle)
- [Commodore 64 (RA)](#commodore-64-ra)
- [Colecovision (RA)](#colecovision-ra)
- [Daphne (Standalone)](#daphne-standalone)
- [Gameandwatch (RA)](#gameandwatch-ra)
- [Mame / CPS / NEOGEO / CLASSICS (groovymame/RA)](#mame--cps--neogeo--classics-groovymamera)
- [HBmame (groovymame) :factory_worker:](#hbmame-groovymame-factory_worker)
- [Model 2 (wine) :factory_worker:](#model-2-wine-factory_worker)
- [Model 3 (Standalone)](#model-3-standalone)
- [MSX (RA)](#msx-ra)
- [Neogeo CD (RA)](#neogeo-cd-ra)
- [Neogeo Pocket Color (RA) :factory_worker:](#neogeo-pocket-color-ra-factory_worker)
- [Nintendo 3DS (RA) :factory_worker:](#nintendo-3ds-ra-factory_worker)
- [Nintendo DS (RA) :factory_worker:](#nintendo-ds-ra-factory_worker)
- [Nintendo Gamecube / Wii (RA/Standalone)](#nintendo-gamecube--wii-rastandalone)
- [Nintendo GBA (RA)](#nintendo-gba-ra)
- [Nintendo GB / Color (RA) :factory_worker:](#nintendo-gb--color-ra-factory_worker)
- [Nintendo 64 (RA)](#nintendo-64-ra)
- [Nintendo Entertainment System - NES (RA)](#nintendo-entertainment-system---nes-ra)
- [Super Nintendo - SNES / SNES MSU1 (RA)](#super-nintendo---snes--snes-msu1-ra)
- [OpenBOR  (openbor) :factory_worker:](#openbor--openbor-factory_worker)
- [PC Engine / PC Engine CD (RA)](#pc-engine--pc-engine-cd-ra)
- [Playstation (RA)](#playstation-ra)
- [Playstation 2 (Standalone)](#playstation-2-standalone)
- [Playstation Portable (Standalone)](#playstation-portable-standalone)
- [Sega 32X (RA)](#sega-32x-ra)
- [Sega Mega CD (RA)](#sega-mega-cd-ra)
- [Sega Dreamcast - DC (Standalone)](#sega-dreamcast---dc-standalone)
- [Sega GameGear - GG (RA)](#sega-gamegear---gg-ra)
- [Sega Master System - SMS (RA)](#sega-master-system---sms-ra)
- [Sega Mega Drive / Genesis - MD (RA)](#sega-mega-drive--genesis---md-ra)
- [Sega Saturn (RA)](#sega-saturn-ra)
- [Sega SG1000 (RA) :factory_worker:](#sega-sg1000-ra)
- [Vectrex (RA) :factory_worker:](#vectrex-ra)
- [WonderSwan / Color (RA) :factory_worker:](#wonderswan--color-ra)
- [x68000 (RA)](#x68000-ra)
- [ZX Spectrum (RA)](#zx-spectrum-ra)



## 3DO (RA)
* Core: 4do_libretro 
* ROMS: .bin .cue .chd

## Atari-2600 (RA)
* Core: stella_libretro 
* ROMS: .zip .bin

## Atari-7800 (RA)
* Core: stella_libretro 
* ROMS: .zip .a78

## Atari-Jaguar (RA)
* Core: virtualjaguar_libretro
* ROMS: .zip

## Amiga (RA)
* Core: puae_libretro
* ROMS: .hdf .adf .lha

## Amstrad CPC (RA)
* Core: cap32_libretro
* ROMS: .dsk .zip
* cap32_libretro.cfg: to force use native video (crt_switch_resolution_super = "0")

## Arcade PC (wine) :factory_worker: 
* WIP (RC7)
* ROMS: .sh

## Atomiswave / Naomi (RA/Standalone) :red_circle: 
* Core: Flycast (unstable some random freezes)
* Standalone: /opt/flycast/flycast.rgbux (unstable too but with little optimizations)
* ROMS: .lst .zip .7z
* flycast_libretro.cfg: using recomended video_driver "glcore", if you get a black screen (your card do not supports OpenGL +3) change to "gl".

## Commodore 64 (RA)
* Core: vice_x64sc_libretro
* ROMS: .zip .d64 .crt

## Colecovision (RA)
* Core: bluemsx_libretro
* ROMS: .zip

## Daphne (Standalone)
* Standalone: /opt/daphne/[daphne/singe]
* Launcher: Create an empty file with extension .singe or .daphne in /opt/systems/daphne/games to launch the game with each core. Ex: lair.daphne or hayate.singe

## Gameandwatch (RA)
* Core: gw_libretro
* ROMS: .mgw

## Mame / CPS / NEOGEO / CLASSICS (groovymame/RA)
* PATH: /opt/groovymame/mame64
* Configs: /home/arcade/.mame
* Saves: /home/arcade/Saves/mame
* default-ra version: mame2010 (change in his launcher: /opt/RGBux/frontend/launchers/run_lr-mame.sh)
* Launcher: If you want just some roms working with RA, place an empty file with the _romname.zip_ on `roms` and copy the _ra-rom-version_ on `/opt/systems/mame/mame2010`. Ex: place _fantjour.zip_ (empty file) on `/opt/systems/mame/roms`, place _fantjour.zip_ (mame2010 version) on `/opt/systems/mame/mame2010` in EmulationStation press [SELECT] and configure this rom to run with his launcher **run_lr-mame.sh**

## HBmame (groovymame) :factory_worker: 
* WIP (RC7)

## Model 2 (wine) :factory_worker: 
* WIP (RC7)

## Model 3 (Standalone)
* Standalone: /opt/supermodel/supermodel-fs
* Configs/Saves: /home/arcade/Saves/model3
* Official Doc: [https://www.supermodel3.com/Usage.html](https://www.supermodel3.com/Usage.html)
* ROMS: .zip

## MSX (RA)
* Core: bluemsx_libretro
* ROMS: .zip .mx2 .dsk

## Neogeo CD (RA)
* Core: neocd_libretro
* ROMS: .chd .cue

## Neogeo Pocket Color (RA) :factory_worker: 
## Nintendo 3DS (RA) :factory_worker: 
## Nintendo DS (RA) :factory_worker: 
* WIP (RC7)

## Nintendo Gamecube / Wii (RA/Standalone)
* Core: dolphin_libretro
* Standalone: /opt/dolphin/dolphin-emu
* ROMS: .iso .gcz .wbfs
* dolphin_libretro.cfg: using recomended video_driver "glcore", if you get a black screen (your card do not supports OpenGL +3) change to "gl".

## Nintendo GBA (RA)
* Core: mgba_libretro
* Roms: .zip

## Nintendo GB / Color (RA) :factory_worker: 
* WIP (RC7)

## Nintendo 64 (RA)
* Cores: parallel_n64_libretro, mupen64plus_next_libretro, mupen64plus_libretro
* ROMS: .zip .z64 .n64

## Nintendo Entertainment System - NES (RA)
* Cores: fceumm_libretro, mesen_libretro
* ROMS: .zip .nes

## Super Nintendo - SNES / SNES MSU1 (RA)
* Cores: snes9x_libretro, bsnes_mercury_performance_libretro, bsnes_mercury_accuracy_libretro, snes9x2005_plus_libretro, mesen-s_libretro
* ROMS: .zip .smc .sfc
* bsnes_*_libretro.cfg: to force use a more compatible 1920x super-resolution (crt_switch_resolution_super = "1920")

## OpenBOR  (openbor) :factory_worker: 
* WIP (RC7)

## PC Engine / PC Engine CD (RA)
* Core: mednafen_pce_libretro
* ROMS: .zip .chd

## Playstation (RA)
* Cores: pcsx_rearmed_libretro, mednafen_psx_libretro, mednafen_psx_hw_libretro
* ROMS: .cue .bin .pbp .iso .chd

## Playstation 2 (Standalone)
* Requieres install: RGBux / installers / PS2
* ROMS: .iso .cue .bin .mds
* SETUP: /opt/games/PCSX2-linux.sh
* Guide: https://github.com/rgb-x/system/wiki/%5BGUIA%5D-Configuracion-de-PCSX2-con-RGBUX-(es)

## Playstation Portable (Standalone)
* PATH: /opt/ppsspp/PPSSPPSDL
* ROMS: .iso .cso

## Sega 32X (RA)
* Core: picodrive_libretro
* ROMS: .zip .32x

## Sega Mega CD (RA)
* Cores: genesis_plus_gx_libretro, picodrive_libretro
* ROMS: .chd .cue

## Sega Dreamcast - DC (Standalone)
* PATH: /opt/redream/redream
* Config: /opt/redream/redream.cfg
* ROMS: .zip .cdi .gdi .chd

## Sega GameGear - GG (RA)
* Cores: genesis_plus_gx_libretro, picodrive_libretro, gearsystem_libretro
* ROMS: .zip .gg

## Sega Master System - SMS (RA)
* Core: genesis_plus_gx_libretro
* ROMS: .zip .sms

## Sega Mega Drive / Genesis - MD (RA)
* Cores: genesis_plus_gx_libretro, picodrive_libretro
* ROMS: .zip .bin .md

## Sega Saturn (RA)
* Cores: mednafen_saturn_libretro, kronos_libretro
* ROMS: .cue .m3u .chd

## Sega SG1000 (RA) :factory_worker:
## Vectrex (RA) :factory_worker:
## WonderSwan / Color (RA) :factory_worker:
* WIP (RC7)

## x68000 (RA)
* Core: px68k_libretro
* ROMS: .zip .7z .dim
* px68k_libretro.cfg: forced native resolution but some games still fail. WIP (RC7)

## ZX Spectrum (RA)
* Core: fuse_libretro
* ROMS: .z80 .tap .tzx