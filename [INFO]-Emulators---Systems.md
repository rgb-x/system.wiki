Add new systems/cores/paths: SMB (emulationstation) and edit es_systems.cfg

# 3DO (RA)
* Core: 4do_libretro 
* ROMS: .bin .cue .chd

# Atari-2600 (RA)
* Core: stella_libretro 
* ROMS: .zip .bin

# Atari-7800 (RA)
* Core: stella_libretro 
* ROMS: .zip .a78

# Atari-Jaguar (RA)
* Core: virtualjaguar_libretro
* ROMS: .zip

# Amiga (RA)
* Core: puae_libretro
* ROMS: .hdf .adf .lha

# Amstrad CPC (RA)
* Core: cap32_libretro
* ROMS: .dsk .zip
* cap32_libretro.cfg: to force use native video (crt_switch_resolution_super = "0")

# Arcade PC (wine) :factory_worker: 
* WIP (RC7)
* ROMS: .sh

# Atomiswave / Naomi (RA/Standalone) :red_circle: 
* Core: Flycast (unstable some random freezes)
* Standalone: /opt/flycast/flycast.rgbux (unstable too but with little optimizations)
* ROMS: .lst .zip .7z
* flycast_libretro.cfg: using recomended video_driver "glcore", if you get a black screen (your card do not supports OpenGL +3) change to "gl".

# Commodore 64 (RA)
* Core: vice_x64sc_libretro
* ROMS: .zip .d64 .crt

# Colecovision (RA)
* Core: bluemsx_libretro
* ROMS: .zip

# Daphne (daphne)
* Standalone: /opt/daphne/[daphne/singe]
* Launcher: Create an empty file with extension .singe or .daphne in /opt/systems/daphne/games to launch the game with each core. Ex: lair.daphne or hayate.singe

# Gameandwatch (RA)
* Core: gw_libretro
* ROMS: .mgw

# Mame / CPS / NEOGEO / CLASSICS (groovymame/RA)
* See [MAME]

# HBmame (groovymame) :factory_worker: 
* WIP (RC7)

# Model 2 (wine) :factory_worker: 
* WIP (RC7)

# Model 3 (supermodel custom)
* Standalone: /opt/supermodel/supermodel-fs
* Configs/Saves: /home/arcade/Saves/model3
* ROMS: .zip

# MSX (RA)
* Core: bluemsx_libretro
* ROMS: .zip .mx2 .dsk

# Neogeo CD (RA)
* Core: neocd_libretro
* ROMS: .chd .cue

# Neogeo Pocket Color (RA) :factory_worker: 
# Nintendo 3DS (RA) :factory_worker: 
# Nintendo DS (RA) :factory_worker: 
* WIP (RC7)

# Nintendo Gamecube / Wii (RA/Standalone)
* Core: dolphin_libretro
* Standalone: /opt/dolphin/dolphin-emu
* ROMS: .iso .gcz .wbfs
* dolphin_libretro.cfg: using recomended video_driver "glcore", if you get a black screen (your card do not supports OpenGL +3) change to "gl".

# Nintendo GBA (RA)
* Core: mgba_libretro
* Roms: .zip

# Nintendo GB / Color (RA) :factory_worker: 
* WIP (RC7)

# Nintendo 64 (RA)
* Cores: parallel_n64_libretro, mupen64plus_next_libretro, mupen64plus_libretro
* ROMS: .zip .z64 .n64

# Nintendo Entertainment System - NES (RA)
* Cores: fceumm_libretro, mesen_libretro
* ROMS: .zip .nes

# Super Nintendo - SNES / SNES MSU1 (RA)
* Cores: snes9x_libretro, bsnes_mercury_performance_libretro, bsnes_mercury_accuracy_libretro, snes9x2005_plus_libretro, mesen-s_libretro
* ROMS: .zip .smc .sfc

# OpenBOR  (openbor) :factory_worker: 
* WIP (RC7)

# PC Engine / PC Engine CD (RA)
* Core: mednafen_pce_libretro
* .zip .chd

# Playstation 2 (pcsx2)
* Requieres install: RGBux / installers
* ROMS: .iso .cue .bin .mds


# Dreamcast