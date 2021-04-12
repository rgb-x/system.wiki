Welcome to RGBux documentation.

# Telegram Group
https://t.me/RGBux_News

# Install RGBux

### [Install Guide (Spanish) ](https://github.com/rgb-x/system/wiki/%5B%23%23%23%5D-Instalaci%C3%B3n-de-RGBux-(es))
### [Emulators Info (English/Spanish) ](https://github.com/rgb-x/system/wiki/%5BINFO%5D-Emulators---Systems)

# PATHS

## /opt/sytems 
### SMB: rgbux-systems
GAMES / ROMS

## /etc/emulationstation/es_systems.cfg 
### SMB: rgbux-emulationstation

EmulationStation Config

Aquí podemos configurar el emulador o core con el que van a ser lanzados, los juegos las extensiones de archivo a buscar, como se va a nombrar el  sistema dentro de ES. **Tocar con precaución**

## /opt/retroarch/configs/cores/ 
### SMB: rgbux-ra
Retroarch core config

Aquí podemos editar la configuración de cada core de forma individualizada ([ver tutorial](https://github.com/rgb-x/system/wiki/%5BGUIA%5D-Controles-y-Configuraci%C3%B3n-por-CORE-(es)))

## /home/arcade/
### SMB: rgbux-user
User saves/hiscore and config

## /etc/mame/mame.ini
## /home/arcade/.mame/mame.ini
GroovyMAME config

Esta configuración se aplica a todo el sistema, existe una copia que puede editar el usuario en su propio home, se recomienda no tocar la del sistema y personalizar la del usuario.

# Extras

### /opt/RGBux/bin/15khz-switchres-exec 
Modeline generator

_Este es la ubicación del generador de modelines de  RGBux, nos sirve para poder generar modelines al vuelo. Muy útil para lanzar juegos de wine, por ejemplo._
