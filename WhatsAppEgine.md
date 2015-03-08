#WhatsAppEgine

Para poder interactuar con el servidor de WhatsApp, necesitamos de la librería de [Yowsup](https://github.com/tgalal/yowsup), Además de unas pocas configuraciones que se explicaran en esta sección.

## Yowsup

Yowsup es una biblioteca de Python que le permite hacer todo lo que un cliente normal de WhatsApp podría realizar en su propia cuenta. Yowsup le da el servicio de conexión y uso de esta Red Social y le proporciona todas las capacidades de un cliente oficial con los plenos derechos de encargo WhatsApp.

###Instalación

Esta librería requiere la instalación de Python, además [Python Dateutil](https://pypi.python.org/pypi/python-dateutil).
Instalación en Linux:

`sudo apt-get install python-dateutil`

Puedes descargar e instalarlo para otro sistema operativo desde [Python Dateutil](https://pypi.python.org/pypi/python-dateutil).

Clona el repositorio de Yowsup.

`git clone git://github.com/tgalal/yowsup.git`

Ahora debemos de registrar un numero telefónico para poder conectarnos con el servidor. Nos dirigimos a editar el siguiente archivo de configuración:

`yowsup/src/config.example`  

Dentro de ese archivo editamos de la siguiente manera.

```
cc= 52
phone= 521[Numero Telefónico]
id=
password=
```
Para recibir el password, para la conexión con el servidor, nos redirigiremos a la carpeta "yowsup/src" y  ejecutaremos en la terminal:

```
python yowsup-cli -c config.example --requestcode sms #Verificar por sms
python yowsup-cli -c config.example --requestcode voice #verificar por llamada
```

Tendremos que esperar a que nos llegue un código ???-??? (3 dígitos+ – +3 dígitos). Una vez llegue, procedemos a solicitar nuestra password, ejecutando lo siguiente:

```
python yowsup-cli -c config.example --register ???-???
```
En la terminal nos aparecerá el password, es lo único que tenemos que guardar.

##Configuración

Para que tengamos funcionando nuestro motor de mensajes con WhatsApp, tendremos que copiar el archivo:
`CheckTrips/WhatsApp/MessageEgine.py`

a la dirección donde tengamos instalado Yowsup

`yowsup/src/`   

Ahora abrimos el archivo y modificamos las siguientes lineas de código (51-52). 

```
password = '[password]'
username = '[Numero Telefónico]'
```

Solo resta ejecutar el scrip de python y tendríamos nuestro motor de mensajes de WhatsApp, siempre y cuando antes hayamos echo los pasos del inicio rápido indicado al principio del repositorio.