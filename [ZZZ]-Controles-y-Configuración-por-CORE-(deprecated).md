# DEPRECATED / SIN USO

Esta configuración manual ya no es necesaria, configura tu mando desde rgbux => software => run-menu, entras en input y configura tu mando y guardalo como autoconfig "Save Autoconfig ... ". ¡Ya lo tienes configurado! Si quieres cambiar algún botón para un core en concreto: Pulsa F1 durante la emulación de ese core y ve a controles cambialo y guarda la config para ese core.


:warning: A partir de aquí la información está desactualizada

----

Para configurar un core en concreto, por que quieras cambiarle su modo de vídeo o personalizar los controles para SOLO ese core, se usan ficheros de configuración que nos permiten esta tarea.

Debemos crear un archivo .cfg y copiarlo a la carpeta:  **/opt/retroarch/configs/cores** 
por ejemplo para el core de **pcsx_rearmed_libretro.so**, el archivo se llamaria: **pcsx_rearmed_libretro.cfg**

Un ejemplo de como sería una plantilla base para ese fichero cfg:

    # Settings made here will only override settings in the global retroarch.cfg if placed above the #include line
    
    crt_switch_resolution = "1"
    crt_switch_resolution_super = "0"
    video_font_size = 12
    
    input_player1_a = "a"
    input_player1_a_btn = "0"
    input_player1_b = "z"
    input_player1_b_btn = "1"
    input_player1_l = "q"
    input_player1_l_btn = "4"
    input_player1_r = "w"
    input_player1_r_btn = "5"
    input_player1_select = "rshift"
    input_player1_select_btn = "6"
    input_player1_start = "enter"
    input_player1_start_btn = "7"
    input_player1_x = "s"
    input_player1_x_btn = "2"
    input_player1_y = "a"
    input_player1_y_btn = "3"

    #include "/opt/retroarch/configs/ra-main.cfg"


desde este archivo de configuración podemos decirle a retroarch que use, o no las resoluciones dinámicas, y podemos asignar manualmente los controles.

Podemos cambiar todas las lineas que aparecen en el ejemplo menos esta:

    #include "/opt/retroarch/configs/ra-main.cfg"

_permite coger los otros valores por defecto de retroarch, además SIEMPRE debe ser la última línea de nuestro fichero cfg_

Para orientarnos en el botón que deseamos asignar al mando veréis que cada acción tiene asignada una tecla, y a continuación un botón. La tecla nos sirve de referencia. Por ejemplo el botón **(A)**, tiene asignada la tecla **[A]** del teclado. 


Iniciad un juego y pulsad F1 para entrar en las opciones de retroarch, **settings**:
![01](https://user-images.githubusercontent.com/51505710/63371931-55428400-c385-11e9-910d-972a8bf438d7.jpg)


Luego buscamos la opción **input**:
![02](https://user-images.githubusercontent.com/51505710/63371978-6db29e80-c385-11e9-8f4d-e422500f7407.jpg)


y dentro de input **user 1 binds**:
![03](https://user-images.githubusercontent.com/51505710/63372009-828f3200-c385-11e9-9779-3bc40989e220.jpg)


Como podéis ver el botón (B) tenemos asignada la tecla [Z] y además nuestra botón asignado del mando. Bien pues esta asignación al teclado es la que nos sirve de referencia, para luego asignar el botón que queremos.


A continuación pulsamos para asignar un botón, tened en cuenta que hay que dejar apretado durante unos segundos:
![05](https://user-images.githubusercontent.com/51505710/63372141-d437bc80-c385-11e9-99b0-dc77ed159409.jpg)


Bien ya hemos asignado el botón que queríamos. Podemos volver al juego y probar si realmente funciona, continúa con los demás botones y antes de salir del emulador (ya que se perdería nuestra configuración temporal) pasa cada una de las asignaciones que hayas cambiado a nuestro fichero **pcsx_rearmed_libretro.cfg** y cierra el core.

LISTO!