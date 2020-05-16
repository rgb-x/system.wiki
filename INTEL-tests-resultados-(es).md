# intel - KMS

## Fallos
* Necesita una configuración custom para que detecte correctamente sus salidas de video (fixed #rc6).
* XORG: todas las resoluciones menores de 600 píxels de ancho no están soportadas, la mínima que soporta es 600x240@60 y vibra mucho la imagen. Inestable. Minimo estable 624x240@60 o super-resoluciones.

## Sin testear
* GMAME: con super_width

## Testeado correctamente
* Instalación: Correcta desde #rc5, pero necesita un flag especial en el boot para activarse (sin soporte).
* Retroarch: con super_width a partir de 1920 todos los cores que he probado han funcionado correctamente.
* switchres: funciona perfectamente tanto en modos entrelazados como en super-resoluciones.

## Mejoras
* Permite usar minipc/ssf que no tienen slot de tarjeta, la mayoría de GPUs soportan Vulkan (sin testear).