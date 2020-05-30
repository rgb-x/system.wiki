# :large_blue_circle: intel - KMS :factory_worker: 

# Success :+1: 
* i3 6100 - HD 530 (stable until 624x240@60)
* i5 4570T - HD 4600 (stable until 600x224@60)

# Failed :-1: 
* i3 3470 - HD 2500 (XORG/KMS PLL Error => no image after xfinder)

# Configuración para RGBux
* Ve a RGBux/Software y tanto groovymame como retroarch, configúralos con super-resoluciones.

***

## Fallos
* Necesita una configuración custom para que detecte correctamente sus salidas de video (fixed #rc6).
* XORG: todas las resoluciones menores de 600 píxels de ancho no están soportadas, la mínima que soporta es 600x240@60 y vibra mucho la imagen. Inestable. Minimo estable 624x240@60 o super-resoluciones. Es una pena.

## Testeado correctamente
* Instalación: Correcta desde #rc5, pero necesita un flag especial en el boot para activarse (fixed #rc6).
* GMAME: con super_width a partir de 1920 las roms que he probado han funcionado correctamente.
* Retroarch: con super_width a partir de 1920 todos los cores que he probado han funcionado correctamente.
* switchres: funciona perfectamente tanto en modos entrelazados como en super-resoluciones.

## Mejoras
* Permite usar minipc/ssf que no tienen slot de tarjeta, la mayoría de GPUs soportan Vulkan (sin testear).