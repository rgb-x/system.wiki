# :large_blue_circle: nvidia - nouveau :factory_worker: 
# :large_blue_circle: intel - KMS :factory_worker: 

# Success :+1: 
* GTX 285 (all native resolutions tested are stable) :green_circle: 
* GTX 450/750 (broken one mode 320x240@60) :yellow_circle: 

## Fallos

- No se detectan los puertos correctamente al inicio (fixed on #rc6)
- El restore no funciona por el problema del puerto, pero si lo fuerzas en /etc/RGBux/system.conf, funciona perfecto (fixed #rc6).
- XORG: todas las resoluciones 3xx fallan, curiosamente 256x192 y mas resoluciones pequeñas funcionan. Hay que poner resoluciones a partir de 412 pixels horizontales y activar dynamic en RA. Esto es un problema para los juegos/wine que usan nativamente 320x240 que deben ir entrelazados a 640x480.

## Cambios

- XORG: Usa los puertos con el mismo nombre que KMS.
- GMAME: Funciona el super_width: 3840x0 pero no parece necesario usarlo.

# :red_circle: nvidia - official :-1: 

`415.27-0ubuntu0~gpu18.04.2`

## Problemas

- KMS: No hay conectores en drm. Por tanto los scripts fallan, el más importante rgbux-env.
- KMS: No consigo sacar el inicio a 15Khz: `splash quiet vga=0x311 video=DVI-I-1:640x480ec`
  - Se podría probar con CRT-1 o 0.
  - Por tanto las consolas para depurar (CTRL+ALT+F3) no funcionan.
- XORG: cambia el nombre "15Khz_desktop" a "640x480" y por tanto los restores fallan.
- XORG: todas las resoluciones 3xx fallan, curiosamente 256x192 y mas resoluciones pequeñas funcionan. Hay que poner resoluciones a partir de 412 pixels horizontales.
  - Esto podría ser un problema de mi tarjeta, por que pasa lo mismo con el driver libre (nouveau).
- GMAME: No funciona el super_width: 3840x0 ni ues, ni nada... siempre se ve mal y a veces xrandr peta. Asi que groovy es inutilizable, habría que tirar de libretro-mame.

## Cambios

- XORG: requiere añadir: `Option "ConnectedMonitor" "DVI-I-0"`
- RA: En dynamic funciona todo bien. No he probado mame de libretro, pero supongo que igual.
- VULKAN: requiere wine-4.10 y driver moderno.

## Mejoras

- Poder usar vulkan en wine, PS2 funciona muchísimo mejor.


