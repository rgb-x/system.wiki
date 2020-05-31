# Contenidos

1. [Iniciar RGBux](#iniciar-rgbux)
2. [Inicio de la instalación](#inicio-de-la-instalación)
3. [Almacenamiento](#almacenamiento)
4. [Últimos pasos](#últimos-pasos)
5. [Finalizando la Instalación](#finalizando-la-instalación)
6. [Primer Arranque](#primer-arranque)

# Iniciar RGBux
En primer lugar descargamos la [última ISO de nuestra distro](https://github.com/rgb-x/pool/releases), esta disponible desde varias plataformas, podéis elegir la que queráis. Una vez descargada la grabáis en un pendrive, ya sea con [BALENA](https://www.balena.io/etcher/), [RUFUS](https://rufus.ie/). Se puede testear la distro desde el propio Live, pero debemos realizar la instalación en el PC: usando un monitor normal de PC y una tarjeta ATI. **Importante las tarjetas NVIDIA ([ver tests](https://github.com/rgb-x/system/wiki/%5BTEST%5D-NVIDIA-cards-(es))) y las INTEL no tienen soporte ([ver tests](https://github.com/rgb-x/system/wiki/%5BTEST%5D-INTEL-cards-(es))) pero parecen perfectamente funcionales si las configuras correctamente.**

:warning: Si tu CPU tiene GPU interna y quieres usar la gráfica externa, recuerda deshabilitarla de la BIOS. RGBux espera que sólo tengas una gráfica activa.

En el arranque del PC, se puede elegir desde las opciones de boot de la placa base, si queremos un arranque LEGACY o UEFI. Cualquiera de los dos son válidos. Yo por ejemplo voy a escoger el arranque UEFI:

![arranque pc uefi](https://user-images.githubusercontent.com/560310/83324162-91cfd400-a263-11ea-9053-92a9447fa64d.png)

El pendrive donde tengo RGBux, es el _KingstonData Traveler_.

Después de seleccionarlo va a cargar el siguiente menú:
![menu de rgbux live](https://user-images.githubusercontent.com/560310/83324133-5d5c1800-a263-11ea-8918-e2ace10b7f16.png)

Escogemos la opción **Install 31 Khz** / **Install 31 Khz (GPU nvidia - experimental)** o **Install 31 Khz (GPU intel - experimental)**, estas últimas sin soporte ya que está en estado experimental.

# Inicio de la instalación

Ahora comienza el arranque del sistema, aparecerá directamente el escritorio y verás el icono de Instalar. Para iniciar la instalación, haz click en su icono y aparecerá el primer paso donde debemos seleccionar el puerto que vamos a usar con RGBux:

![elegir puerto](https://user-images.githubusercontent.com/560310/83324171-aa3fee80-a263-11ea-98de-f9e6a1d6d2c8.png)

_En el ejemplo, se selecciona el puerto DVI-I, que se encuentra desconectado, en la imagen se ve el puerto que se encuentra conectado que es el HDMI._

Puede ocurrir que tu tarjeta tenga varios puertos que sean VGA/DVI/DP y no sepas cual exactamente es el que quisieras usar, entonces mi recomendación es que realices la instalación directamente en el puerto que vayas a usar, así no tendrás dudas :+1: 

Por tanto simplemente selecciona el puerto que deseas y verás una pantalla que te confirma el puerto seleccionado:

![puerto seleccionado](https://user-images.githubusercontent.com/560310/83324216-0c005880-a264-11ea-8ffd-5895954ad027.png)


Al pulsar en OK, nos configura el puerto para nuestro tipo de tarjeta (entre paréntesis), pulsad de nuevo OK para continuar.

![puerto configurado](https://user-images.githubusercontent.com/560310/83324192-c6dc2680-a263-11ea-86d9-339f9df0af63.png)

Ahora veréis esta pantalla donde debéis pulsar en **Instalar sistema**:
![introducir contraseñas](https://user-images.githubusercontent.com/560310/83324254-4669f580-a264-11ea-9f0f-fac9e86fe895.png)
![introducir contraseñas 3](https://user-images.githubusercontent.com/560310/83324262-58e42f00-a264-11ea-8f6c-4f89bf4c41f6.png)
Nos pregunta por las contraseñas que vamos a utilizar, podéis poner las que queráis.

# Almacenamiento

En el siguiente paso debemos configurar nuestro disco duro. Si habéis iniciado el pendrive usando UEFI requerirá que créeis una partición EFI para el arranque del sistema, si no podéis simplemente crear las particiones normalmente, hay [una guía de como hacer las particiones con gparted](https://github.com/rgb-x/system/issues/12#issue-476491788), pero no necesitáis otro programa si no queréis complicaros y tampoco tantas particiones con tener el arranque y "/" configurados os sobra para cualquier uso normal...

## Almacenamiento Básico

Primero eliminad las particiones si las hubiera del anterior sistema:

![fdisk0](https://user-images.githubusercontent.com/560310/83324351-ffc8cb00-a264-11ea-8a68-38c244a3c7d3.png)

Tras crear las particiones quedaría algo así:

![fdisk1](https://user-images.githubusercontent.com/560310/83324311-b1b3c780-a264-11ea-876f-0629d9206ef9.png)

## Almacenamiento Avanzado

Si queréis guardar configuraciones/saves (home) y roms (/opt/systems) en otras particiones, para evitar borrarlas si quieres reinstalar o actualizar (en un futuro :wink:). Podéis hacer particiones separadas para estos directorios (en linux no hay unidades de disco separadas todo puede ser parte del sistema).

A modo de ejemplo avanzado _sirmagb_ compartió unas fotos de cómo él particionó su sistema:
![particiones del disco estado inicial](https://user-images.githubusercontent.com/51505710/62419773-c5b08c00-b688-11e9-90c0-154bea1a146c.jpg)

Repasemos las diferentes particiones:
* La partición de **500 MB** es nuestra partición de arranque su punto de montaje es: **/boot/efi** *(necesaria si UEFI)*
* La partición de **15 GB**, es donde se guardarán nuestros saves de los juegos, su punto de montaje es: **/home** (opcional)
* La partición de **60 GB**, es donde se va a instalar el sistema RGBux, su punto de montaje es: **/**
* La partición de **1750 GB**, es donde se van a copiar los juegos, su punto de montaje es: **/opt/systems**. (opcional) *En el desplegable no existe esta opción, la necesitaréis escribir a mano.*

Tened en cuenta que es un ejemplo con un disco duro de 2 TB, extrapolarlo a la capacidad de vuestro disco duro. Ahora os pongo unas capturas de lo explicado sobre los puntos de montaje:
![establezco los 500 mbs como bot-efi](https://user-images.githubusercontent.com/51505710/62419840-bc73ef00-b689-11e9-9c7c-a49cd5059daf.jpg)
![establezco particion de 15 gbs como home](https://user-images.githubusercontent.com/51505710/62419846-cd246500-b689-11e9-991f-4e71524c383f.jpg)
![establezco particion 60 gbs como raiz](https://user-images.githubusercontent.com/51505710/62419849-de6d7180-b689-11e9-96a7-ff07b969e4c0.jpg)
![establezo el resto del espacio como opt-systems](https://user-images.githubusercontent.com/51505710/62419852-efb67e00-b689-11e9-9e1e-a4a60a449c58.jpg)

Y cuando tenemos todos los puntos de montaje establecidos, podemos pulsar en el botón **siguiente**.

# Últimos pasos

Los últimos pasos ya es simplemente iniciar el proceso de la copia de ficheros:

![instalar usando este punto de restauracion](https://user-images.githubusercontent.com/560310/83324472-c0e74500-a265-11ea-99ae-5c745396c4ca.png)

Confirmamos y comienza la instalación:

![instalando el sistema](https://user-images.githubusercontent.com/560310/83324498-e07e6d80-a265-11ea-8fe7-0b3e69e0c29e.png)

Cuando termine el proceso, nos muestra el siguiente mensaje:
![instalacion del sistema completado](https://user-images.githubusercontent.com/560310/83324509-eecc8980-a265-11ea-8f52-2a742f3d67a3.png)

# Finalizando la Instalación

Pulsamos OK y nos devuelve al escritorio, donde debemos pulsar en el icono de apagar el sistema:

![apagar pc](https://user-images.githubusercontent.com/560310/83324513-f9871e80-a265-11ea-9475-b6aacca271be.png)

Apagamos el Pc, desconectamos nuestro monitor de PC o el que usemos para la instalación. Y ya podemos conectar nuestro cable del PC a nuestro CRT. Y tenemos nuestro RGBux instalado!!

# Primer Arranque

La primera vez que inicies RGBux, aparecerá nuestro *xfinder* su labor es encontrar el puerto correcto para que los emuladores usen correctamente tu gráfica.

![imagen](https://user-images.githubusercontent.com/560310/83330192-c789b280-a28d-11ea-96f3-7aa3a88d1d9f.png)

El proceso es semi-automático simplemente debes poner el número que apacerá en pantalla cuando el test consiga encontrarla, sé paciente y ve pulsando ENTER entre cada uno de los tests cada vez que te lo requiera.

![imagen](https://user-images.githubusercontent.com/560310/83330243-0b7cb780-a28e-11ea-8414-6ce1d31c1417.png)

Una vez el haya finalizado RGBux está lista para ser usada. ¡¡DISFRÚTALA!!

* [ROMS y EMULADORES](https://github.com/rgb-x/system/wiki/%5BINFO%5D-Emulators---Systems)
* [RA - Configuración de Controles](https://github.com/rgb-x/system/wiki/%5BRA%5D-Configuraci%C3%B3n-de-controles)