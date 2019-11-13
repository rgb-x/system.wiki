# Creación de un sistema de monitoreo del PC con Glances

Pasos a seguir:
* Instalar Glances:`sudo apt-get install glances`
* Creación de servicio de inicio automático del servidor web
Creación de fichero /etc/systemd/system/glances.service:
> [Unit]
> Description=Glances
> After=network.target

> [Service]
> ExecStart=/usr/local/bin/glances -w
> Restart=on-abort

> [Install]
> WantedBy=multi-user.target

* Enlace del servico al inicio del pc: `sudo systemctl enable glances.service`
* Reiniciar el pc y acceder desde la misma red a su dirección ip en el puerto 61208, por ejemplo: http://192.168.1.105:61208/

(<a href="https://ibb.co/KGgfyJS"><img src="https://i.ibb.co/fSWy0sL/rgbux-Glances-Google-Chrome.jpg" alt="rgbux-Glances-Google-Chrome" border="0"></a>)

