> # Instalación de phyton:

***
## PHYTON WINDOWS:

1. Identifica la versión de Windows que se ejecuta en tu PC. Tendrás que saber si estás ejecutando Windows 95, 98, NT, 2000, ME, XP, Vista o Windows 7.

2. Decide si necesitarás el código fuente de Python. Instalar la fuente es opcional. Python es un software de código abierto, lo que significa que el código está disponible para los programadores para modificar o distribuir a su antojo.

3. Dirígete a la página web Python.org. Todas las distribuciones oficiales del programa se pueden encontrar aquí, incluyendo un archivo. Msi instalador para Windows.

4. Haz clic en el enlace "Descargar". Una lista de archivos aparecerá. Cada archivo es una distribución de Python para una plataforma específica.

5. Encuentra el instalador para tu plataforma. Numerosas versiones de Python están disponibles para entornos Windows. Si eres incapaz de determinar la versión de Windows instalada en tu PC, descarga el instalador binario estándar.

6. Elige el enlace "Windows Installer Python" para un entorno estándar, el "instalador Python AMD64" para equipos que ejecuten Windows 64-bit o el "Python Itanium de Windows Installer" para las computadoras Intel Itanium.

7. Haz clic en el enlace de descarga. Puedes descargar el archivo y luego ejecutarlo, o bien puedes hacerlo automáticamente. Es recomendable descargarlo para que tengas una copia para su uso futuro.

**EJECUTA EL INSTALADOR:**

1. Ejecuta el instalador, si no lo ejecutaste automáticamente desde el diálogo de descarga. Busca el archivo. Msi usando Windows explorer y ejecútalo. Un programa de instalación se abrirá. Haz clic en "Instalar para todos los usuarios" y luego en "Siguiente".

2. Escoge un directorio de instalación para Python. El valor por defecto, "C: \ Python25", se recomienda, ya que pueden darse situaciones en que será útil para que escribas la ruta completa al intérprete de Python desde la línea de comandos. Un nombre de directorio corto en la unidad C: \ es más fácil de escribir.

3. Elige las funciones que deseas instalar y haz clic en "Siguiente" para iniciar la instalación. Espera unos minutos para que el proceso se complete. Una vez que se haya instalado Python, haz clic en "Finalizar" para cerrar el instalador.

4. Haz clic en "Programas", "Python 2.5" y luego "Python" desde el menú Inicio de Windows para probarlo. Una ventana en negro y blanco se abrirá con un comando interactivo de Python del sistema. Una vez que hayas confirmado que el programa está instalado correctamente, cierra la ventana.

5. Abre un prompt de comando haciendo clic en "Inicio" y luego en "Ejecutar". Cuando el diálogo se abra, escribe "cmd" en el cuadro de búsqueda y presiona "Aceptar". Ejecutar los programas de Python desde la línea de comandos es una forma útil de ver el destino y pasar parámetros.

6. Cambia a tu directorio de Python. Si aceptas el directorio por defecto, escribe "cd C: \ Python25" en el prompt del comando y presiona "Enter". Si lo has instalado en otro lugar, cambia "C: \ Python25" a la carpeta de instalación. Escribe "python" y presiona "Enter" para iniciar la línea de comandos de Python del sistema.

## PHYTON LINUX:

- Escribir el siguiente comando para instalar python en linux:

$ sudo apt-get install python2.7

- Una nota para los usuarios de Red Hat / RHEL / CentOS:
Puede instalar python de la siguiente manera:

$ sudo yum install python


- O instalar python de esta otra manera:

$ yum install python

## PHYTON MAC OS X:

Python viene pre-instalado en Mac OS X por lo que es fácil de comenzar a usar. Sin embargo, para tomar ventaja de las últimas versiones de Python, usted tendrá que descargar e instalar las nuevas versiones junto a los del sistema. La forma más fácil de hacerlo es instalar uno de los instaladores binarios para OS X desde la [página de descarga de Python](https://www.python.org/download/) . Los instaladores están disponibles para los últimos Python 3 y Python 2 versiones que funcionan en todos los equipos Mac que ejecutan Mac OS X 10.5 y posteriores.

Versiones de Python incluyen IDLE , entorno de desarrollo interactivo integrado de Python. Si descarga e instala Python desde la página de la liberación, es posible que tenga que descargar e instalar una nueva versión de Tcl / Tk para OS X. Consulte la IDLE y Tkinter en la página OS X para obtener más información.

Se puede ejecutar un intérprete de Python haciendo doble clic en Aplicaciones / Utilidades / Terminal y escribiendo python3 (si ha instalado una versión de Python 3) o python (para usar Python 2) en la ventana que se abre. También puede iniciar IDLE para la versión de Python que haya instalado haciendo doble clic en su icono en la carpeta de la versión de Python adecuado en la Aplicaciones carpeta o también puede simplemente escribir idle3 o inactivo en una ventana de terminal.

Hay muchos miles de paquetes de software Python adicionales disponibles a través PyPI , el índice de paquetes de Python. Le recomendamos que utilice el pip herramienta para simplificar la instalación y gestión de paquetes adicionales. pip se incluye con Python 3.4 liberaciones; para versiones anteriores, siga el pip install instrucciones.

> # MONGO DB:

***
##LINUX:

- Importe la clave pública utilizada por el sistema de gestión de paquetes. 
Las herramientas de gestión de paquetes de Ubuntu (es decir, dpkg y apt ) garantizar su consistencia y autenticidad al exigir que los distribuidores firmar paquetes con claves GPG. Emita el comando siguiente para importar la clave GPG pública MongoDB :
**sudo apt-key adv --keyserver hkp: //keyserver.ubuntu.com: 80 --recv 7F0CEB10**


- Crear un archivo de lista para MongoDB. 
Cree el **/etc/apt/sources.list.d/mongodb.list** archivo de lista con el siguiente comando:

**echo  'deb http://downloads-distro.mongodb.org/repo/ubuntu-advenedizo 10gen dist' | sudo tee /etc/apt/sources.list.d/mongodb.list**

- Actualizar la base de datos local de paquetes. 
Emita el comando siguiente para recargar la base de datos local del paquete:

**sudo apt-get update**

- Instale los paquetes de MongoDB. 
Puede instalar la última versión estable de MongoDB o una versión específica de MongoDB.

- Instale la última versión estable de MongoDB. 
Emita el siguiente comando:

**sudo apt-get install -y MongoDB-org**


Aunque se puede especificar cualquier versión disponible de MongoDB, apt-get actualizará los paquetes cuando una nueva versión está disponible. Para evitar actualizaciones no deseadas, fijar el paquete. Para fijar la versión de MongoDB en la versión actualmente instalada, emitir la siguiente secuencia de comandos:

**echo "mongodb-org hold" | sudo dpkg --set-selections**

**echo "mongodb-org-server hold" | sudo dpkg --set-selections**

**echo "mongodb-org-shell hold" | sudo dpkg --set-selections**

**echo "mongodb-org-mongos hold" | sudo dpkg --set-selections**

**echo "mongodb-org-tools hold" | sudo dpkg --set-selections**


Las versiones anteriores de paquetes MongoDB utilizan diferentes convenciones de nombres. Ver la versión 2.4 de la documentación para obtener más información .

### EJECUTAR MongoDB 

La instancia MongoDB almacena sus archivos de datos en / var / lib / mongodb y sus archivos de registro en / var / log / MongoDB por defecto, y se ejecuta utilizando la MongoDB cuenta de usuario. Puede especificar directorios de registro y archivo de datos alternas en /etc/mongodb.conf . Ver systemLog.path y storage.dbPath para obtener información adicional.

Si cambia el usuario que ejecuta el proceso de MongoDB, usted debe modificar los derechos de control de acceso para el directorio / var / lib / mongodb y / log / var / MongoDB directorios para dar a este usuario el acceso a estos directorios.

- Iniciar MongoDB. 
Emita el mandato siguiente para iniciar mongod :

**sudo service mongod start**

- Compruebe que MongoDB ha iniciado correctamente 
Verifique que el mongod proceso se ha iniciado satisfactoriamente comprobando el contenido del archivo de registro en /var/log/mongodb/mongod.log para una lectura línea

**[initandlisten] waiting for connections on port <port>**

 donde <port> es el puerto configurado en /etc/mongod.conf , 27017 de forma predeterminada.

- Deje de MongoDB. 
Según sea necesario, puede detener el mongod proceso emitiendo el siguiente comando:

**sudo service mongod stop**

- Reinicie MongoDB. 
Emita el comando siguiente para reiniciar mongod :

**sudo service mongod restart**
 
- Comience a utilizar MongoDB. 
Para comenzar a utilizar MongoDB, vea Introducción a MongoDB . Considera también la Notas de producción de documentos antes de implementar MongoDB en un entorno de producción. Para mayor información visita la pagina de [instalación de MONGO DB – Linux] (http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat-centos-or-fedora-linux/).

## MAC OS X:


Puede instalar MongoDB con Homebrew o manualmente. Esta sección describe tanto.

**Instalar MongoDB con Homebrew**

Homebrew instala los paquetes binarios basados en fórmulas publicadas "." Esta sección describe cómo actualizar cerveza a los últimos paquetes e instalar MongoDB. Homebrew requiere una configuración inicial y la configuración, lo que está más allá del alcance de este documento.

- Actualización de la base de datos de paquetes de Homebrew. 

En un shell del sistema, ejecute el comando siguiente:

**brew update**

- Instalar MongoDB. 

Puede instalar MongoDB con vía brew con varias opciones diferentes. Utilice una de las siguientes operaciones:

**Instale el MongoDB Binarios** 

Para instalar los archivos binarios de MongoDB, emita el siguiente comando en un shell del sistema:

**brew install mongodb**

 Construir MongoDB de la Fuente con SSL Soporte 

Construir MongoDB desde los archivos de origen e incluyen soporte SSL, emita el siguiente desde un shell del sistema:

**brew install mongodb --with openssl**


**Instale el Desarrollo Últimas versiones de MongoDB**

**Para instalar la última versión de desarrollo para su uso en pruebas y desarrollo, emita el siguiente comando en un shell del sistema:**

**brew install mongodb --devel**

**Instalar MongoDB manualmente**

Sólo instale MongoDB usar este procedimiento si usted no puede usar homebrew .


**Descargar los archivos binarios para la liberación deseada de MongoDB.**
- Descargar los binarios de https://www.mongodb.org/downloads .

Por ejemplo, para descargar la última versión a través de la cáscara, emitir el siguiente:

**curl -O http://downloads.mongodb.org/osx/mongodb-osx-x86_64-2.6.4.tgz**

- Extraiga los archivos del archivo descargado. 
Por ejemplo, desde un shell del sistema, se puede extraer a través del alquitrán de comandos:

**tar -zxvf MongoDB-osx-x86_64-2.6.4.tgz**

- Copie el archivo extraído en el directorio de destino. 
Copia la carpeta extraída a la ubicación desde la que MongoDB se ejecutará.

**mkdir -p mongodb**
**cp -R -n mongodb-osx-x86_64-2.6.4/ mongodb**
 

**Asegúrese de que la ubicación de los binarios es en el CAMINO variable.**
Los binarios MongoDB están en el / bin del directorio del archivo. Para asegurar que los binarios están en su CAMINO , puede modificar su CAMINO.

Por ejemplo, puede agregar la línea siguiente al de su shell rc archivo (por ejemplo ~ / bashrc ):

export PATH=<mongodb-install-directory>/bin:$PATH

Reemplace <mongodb-install-directory>  con la ruta de acceso al archivo MongoDB extraído.

**EJECUTAR MongoDB**

- Crear el directorio de datos. 
Antes de empezar a MongoDB, por primera vez, crear el directorio en el que el mongod proceso escribirá los datos. Por defecto, el mongod proceso utiliza el / data / db directorio. Si crea un directorio distinto a éste, debe especificar que el directorio en el dbpath opción al arrancar el mongod proceso más adelante en este procedimiento.

El comando de ejemplo siguiente, se crea el defecto / data / db directorio:

**mkdir-p / data / db**

- Establecer permisos para el directorio de datos. 
Antes de ejecutar mongod por primera vez, asegúrese de que la cuenta de usuario que ejecuta mongod ha permisos de lectura y escritura para el directorio.

**- Ejecute MongoDB.** 
Para ejecutar MongoDB, ejecute el mongod proceso en el símbolo del sistema. Si es necesario, especifique la ruta de la mongod o el directorio de datos. Vea los siguientes ejemplos.

Correr sin especificar rutas 
Si su sistema CAMINO variables incluye la ubicación de la mongod binario y si utiliza el directorio de datos por defecto (es decir, / data / db ), simplemente introduzca mongod en el símbolo del sistema:

**mongod**

- Especifique la ruta de la mongod
Si su CAMINO no incluye la ubicación de la mongod binario, introduzca la ruta completa al mongod binario en el símbolo del sistema:

**<path to binary>/mongod**

- Especifique la ruta de acceso del directorio de datos 
Si usted no utiliza el directorio de datos por defecto (es decir, / data / db ), especifique la ruta de acceso al directorio de datos usando el --dbpath opción:

**mongod --dbpath <path to data directory>**

- Deje de MongoDB, según sea necesario. 
Para detener MongoDB, presione Control + C en la terminal donde el mongod está ejecutando la instancia.

- Comience a utilizar MongoDB. 
Para comenzar a utilizar MongoDB, vea Introducción a MongoDB . Considera también la Notas de producción de documentos antes de implementar MongoDB en un entorno de producción.

Para mayor información visita la pagina de [instalación de MONGO DB – Mac Os X] (http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/).

##WINDOWS:


**Instalar MongoDB** 

-Determine qué MongoDB construir lo que necesita. 
Hay tres compilaciones de MongoDB para Windows:

1. MongoDB para Windows Server 2008 R2 edición (es decir 2008R2) sólo se ejecuta en Windows Server 2008 R2, Windows 7 de 64 bits y las versiones más recientes de Windows. Esta acumulación se aprovecha de las mejoras recientes a la plataforma Windows y no puede funcionar con versiones anteriores de Windows.

2. MongoDB para Windows de 64 bits se ejecuta en cualquier versión de 64 bits de Windows más reciente que la de Windows XP, incluyendo Windows Server 2008 R2 y Windows 7 de 64 bits.

3. MongoDB para Windows de 32 bits se ejecuta en cualquier versión de 32 bits de Windows más reciente que la de Windows XP. Las versiones de 32 bits de MongoDB son solamente para los sistemas más antiguos y para su uso en sistemas de prueba y desarrollo. Las versiones de 32 bits de MongoDB sólo admiten bases de datos más pequeño que 2 GB.

Para saber qué versión de Windows que está ejecutando, escriba el siguiente comando en el símbolo del sistema :

**wmic os get osarchitecture**

- Descarga MongoDB para Windows. 
Descargue la versión más reciente producción de MongoDB desde el [página de descargas MongoDB]( http://www.mongodb.org/downloads?_ga=1.104694402.306079686.1412535381) . Asegúrese de descargar la versión correcta de MongoDB para su sistema de Windows. Las versiones de 64 bits de MongoDB no funciona con Windows de 32 bits.

- Instalar el archivo descargado. 
En el Explorador de Windows, busque el archivo descargado MongoDB msi, que normalmente se encuentra en el valor por defecto Descargas carpeta. Haga doble clic en el msi archivo. Un conjunto de pantallas aparecerá para guiarle a través del proceso de instalación.

- Mueva la carpeta MongoDB a otra ubicación (opcional). 
Para mover la carpeta de MongoDB, debe emitir el comando de movimiento como administrador. Por ejemplo, para mover la carpeta a C: \ MongoDB :

Seleccione el menú Inicio > Todos los programas > Accesorios .

Haga clic en Símbolo del sistema y seleccione Ejecutar como administrador en el menú emergente.

Emita los siguientes comandos:

**cd \move C:\mongodb-win32-* C:\mongodb**

MongoDB es autónomo y no tiene ninguna otra dependencias del sistema. Puede ejecutar MongoDB desde cualquier carpeta que elija. Puede instalar MongoDB en cualquier carpeta (por ejemplo, D: \ test \ mongodb )

**EJECUTAR MongoDB**

ADVERTENCIA
No haga mongod.exe visible en las redes públicas sin correr en "Modo seguro" con el auth ajuste. MongoDB está diseñado para ejecutarse en entornos de confianza, y la base de datos no permite "Modo seguro" de forma predeterminada.

- Configuración del entorno de MongoDB. 
MongoDB requiere un directorio de datos para almacenar todos los datos. Ruta del directorio de datos predeterminado de MongoDB es \ data \ db . Crear esta carpeta con los siguientes comandos desde un símbolo del sistema :

**md  \ data\ db**

Puede especificar una ruta alternativa para archivos de datos utilizando el --dbpath opción para mongod.exe , por ejemplo:

**C: \ mongodb \ bin \ mongod.exe --dbpath d: \ test \ mongodb \ data**

Si la ruta incluye espacios, escriba la ruta completa entre comillas, por ejemplo:

**C: \ mongodb \ bin \ mongod.exe --dbpath "d: \ data test \ db mongo"**

**Iniciar MongoDB.**
Para empezar a MongoDB, ejecute mongod.exe . Por ejemplo, desde el símbolo del sistema :

**C:\Program Files\MongoDB\bin\mongod.exe**

Esto inicia el proceso principal MongoDB base de datos. La espera para las conexiones mensaje en la salida de la consola indica que la mongod.exe proceso se está ejecutando con éxito.

Dependiendo del nivel de seguridad de su sistema, Windows puede aparecer una alerta de seguridad de la caja de diálogo sobre el bloqueo de "algunas características" de C: \ Program Files \ MongoDB \ bin \ mongod.exe de la comunicación en redes. Todos los usuarios deben seleccionar Private Networks, tales como mi casa o el trabajo de red y haga clic en Permitir acceso . Para obtener información adicional acerca de la seguridad y MongoDB, consulte la [documentación de seguridad]( http://docs.mongodb.org/manual/core/security/) .

- Conecte con MongoDB. 
Para conectarse a MongoDB a través de la mongo.exe shell, abra otro símbolo del sistema . Al conectar, especifique el directorio de datos si es necesario. Este paso ofrece varios comandos de ejemplo de conexión.

Si la instalación de MongoDB utiliza el directorio de datos por defecto, conectarse sin especificar el directorio de datos:

**C: \ mongodb \ bin \ mongo.exe**

Si la instalación utiliza un directorio de datos diferente, especifique el directorio al conectar, como en este ejemplo:

**C: \ mongodb \ bin \ mongod.exe --dbpath d: \ test \ mongodb \ data**

Si la ruta incluye espacios, escriba la ruta completa entre comillas dobles. Por ejemplo:

**C:\mongodb\bin\mongod.exe --dbpath "d:\test\mongo db data"**


- Comience a utilizar MongoDB. 
Para comenzar a utilizar MongoDB, vea Introducción a MongoDB . Considera también la Notas de producción de documentos antes de implementar MongoDB en un entorno de producción.

**Configurar un servicio de Windows para MongoDB**

**NOTA**

Hay un problema conocido para MongoDB 2.6.0, SERVER-13515 , lo que impide el uso de las instrucciones de esta sección. Para MongoDB 2.6.0, utilizar manualmente Crear un servicio de Windows para MongoDB para crear un servicio de Windows para MongoDB.

- Configurar los directorios y archivos. 
Crear un archivo de configuración y una ruta de directorio de salida del registro MongoDB ( logpath ):

- Crear un directorio específico para los archivos de registro de MongoDB.
**md "C:\Program Files\MongoDB\log"**
En el símbolo del sistema , cree un archivo de configuración para el logpath opción para MongoDB:

**echo logpath=C:\Program Files\MongoDB\log\mongo.log > "C:\Program Files\MongoDB\mongod.cfg"**

**Ejecute el servicio MongoDB.** 

- Ejecutar todos los siguientes comandos en el símbolo del sistema con “privilegios de administrador”.

Instale el servicio de MongoDB. Para --install para tener éxito, usted debe especificar la logpath opción en tiempo de ejecución.

**"C:\Program Files\MongoDB\bin\mongod.exe" --config "C:\Program Files\MongoDB\mongod.cfg" --install**

- Modifique la ruta de acceso al mongod.cfg archivo según sea necesario.

Para utilizar un suplente dbpath , especifique la ruta del archivo de configuración (C:\ProgramFiles\MongoDB\mongod.cfg) o en la línea de comandos con el --dbpath opción.

Si el dbpath directorio no existe, mongod.exe no arranca. El valor predeterminado para dbpath se \ data \ db .

Si es necesario, puede instalar servicios para varias instancias de mongod.exe o mongos.exe . Instale cada servicio con un único --serviceName y --serviceDisplayName . Utilice múltiples instancias solamente cuando existan suficientes recursos del sistema y el diseño de su sistema lo requiere.

- Detener o eliminar el servicio de MongoDB, según sea necesario. 
Para detener el servicio MongoDB utilice el siguiente comando:

**net  stop  MongoDB**

Para eliminar el uso del servicio MongoDB el siguiente comando:

**"C: \ Program files \ MongoDB \ bin \ mongod.exe"  - -remove**


Crear manualmente un servicio de Windows para MongoDB 

El siguiente procedimiento supone que ha instalado MongoDB usando el instalador MSI, con la ruta predeterminada C: \ Program Files \ MongoDB 2.6 estándar .

Si ha instalado en un directorio alternativo, usted tendrá que ajustar las rutas en su caso.

- Abra un símbolo del sistema de administrador. 

**Windows 7 / Vista / Server 2008 (y R2)**
Presione Win + R , luego escriba cmd y, a continuación, pulse Ctrl + Shift + Enter .

**Windows 8** 
Presione Win + X , luego presione A .

Ejecutar los pasos restantes de la línea de comandos de administrador.

- Crear directorios. 
Crear directorios para su base de datos y archivos de registro:

**mkdir c: \ data \ db**
**mkdir c: \ data \ log**

- Crear un archivo de configuración. 
Crear un archivo de configuración . Este archivo puede incluir cualquiera de las opciones de configuración para mongod , pero debe incluir una opción válida para los logpath :

- A continuación se crea un archivo de configuración, especificando tanto el logpath y los DBPATH configuración en el archivo de configuración:

**echo logpath=c:\data\log\mongod.log> "C:\Program Files\MongoDB 2.6 Standard\mongod.cfg"**
**echo dbpath=c:\data\db>> "C:\Program Files\MongoDB 2.6 Standard\mongod.cfg"**

- Crear el servicio MongoDB. 
Crear el servicio MongoDB.

sc.exe requiere un espacio entre "=" y los valores de configuración (por ejemplo, "binPath ="), y un "" para escapar de las comillas dobles.

**sc.exe create MongoDB binPath= "\"C:\Program Files\MongoDB 2.6 Standard\bin\mongod.exe\" --service --config=\"C:\Program Files\MongoDB 2.6 Standard\mongod.cfg\"" DisplayName= "MongoDB 2.6 Standard" start= "auto"**

Si creado con éxito, el siguiente mensaje de registro mostrará:

**[SC] CreateService SUCCESS**

- Inicie el servicio de MongoDB. 
**net  start  MongoDB**

- Detener o eliminar el servicio de MongoDB, según sea necesario. 
Para detener el servicio MongoDB, utilice el siguiente comando:

**net  stop  MongoDB**

Para quitar el servicio MongoDB, primero detenga el servicio y ejecute el siguiente comando:
**sc . exe  eliminar  MongoDBX**

Para mayor información visita la pagina de [instalación de MONGO DB – Windows] (http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/).

> #NODE JS:
***

##WINDOWS:

Si estás en Windows, al pulsar sobre Install te descargará el instalador para este sistema, un archivo con extensión "msi" que como ya sabes, te mostrará el típico asistente de instalación de software.
Una vez descargado, ejecutas el instalador y ¡ya lo tienes!

A partir de ahora, para ejecutar "Node" tienes que irte a la línea de comandos de Windows e introducir el comando "node".

Nota: Ya debes saberlo, pero a la línea de comandos de Windows se accede desde el menú de inicio, buscas "cmd" y encuentras el cmd.exe, que abre la línea de comandos. En algunos sistemas Windows anteriores a 7 accedes también desde el menú de inicio, utilizas la opción "Ejecutar" del menú de inicio y escribes "cmd".

##LINUX: 

Puedes instalarlo de muchas maneras. Lo más interesante sería bajartelo de los repositorios de tu distribución para que se actualice automáticamente cuando suban nuevas versiones. Pero en mi caso, el centro de software de Ubuntu me ofrece hoy la versión 0.6.12 y a mi me gustaría contar con la 0.8.15, que es la que ofrecen en el sitio oficial de Node.JS.
Para solucionar esta situación podemos usar otros repositiorios y para ello te ofrecen en la siguiente referencia instrucciones para instalar Node.JS desde diferentes gestores de paquetes, para las distribuciones más habituales.


Siguiendo esa referencia, en mi ubuntu he ejecutado los siguientes comandos para instalar la última versión:

**sudo apt-get install python-software-properties**
**sudo add-apt-repository ppa:chris-lea/node.js**
**sudo apt-get update**
**sudo apt-get install nodejs npm**

También si lo deseas, desde la página de descargas de Node accederás a los binarios de Linux o al código fuente para complilarlo.

##Instalar NodeJS en Mac

Revisemos la primera opción, para esto abrimos nuestro Terminal y ejecutamos lo siguientes comandos.

**$ git clone --depth 1 git://github.com/joyent/node.git**
**$ cd node**
**$ git checkout v0.6.2 #actual versión estable**
**$ ./configure**
**$ make j2**
**$ sudo make install**

Con esto tenemos lista la instalación de Node.js en nuestro Mac.

La segunda opción y aun mas sencilla es instalar Node.js a través del Paquete de Instalación propio para Mac, lo descargamos desde node-v0.6.2.pkg Macintosh installer.
Instalación Node.js en OS X - Verificamos los path's
Con esto tenemos lista la instalación, podemos verificar en nuestro Terminal ejecutando el siguiente comando.

**$ node -v**
**v0.6.2**


Si desea instalar un módulo NPM a nivel global, asegúrese de utilizar la bandera -g, por ejemplo:
npm install forever -g

Las recomendaciones generales relativas módulo NPM instalación desde 1.0RC (tomadas de blog.nodejs.org ):
Si va a instalar algo que desea utilizar en su programa, usando require ('lo que sea'), a continuación, instalarlo localmente , en la raíz de su proyecto.
Si va a instalar algo que desea utilizar en su concha, en la línea de comandos o algo, instalarlo a nivel mundial , por lo que sus binarios terminan en la variable de entorno PATH.
Acabo de utilizar recientemente esta recomendación y bajé bastante bien. He instalado para siempre a nivel mundial (ya que es una herramienta de línea de comandos) y todos mis módulos de la aplicación a nivel local.
Sin embargo, si desea utilizar algunos módulos a nivel mundial (es decir, expresar o MongoDB), tome este consejo (también tomado de blog.nodejs.org ):
Por supuesto, hay algunos casos en los que desea hacer las dos cosas. Café-guión y expreso ambos son buenos ejemplos de aplicaciones que tienen una interfaz de línea de comandos, así como una biblioteca. En esos casos, se puede hacer uno de lo siguiente:
Instalarlo en ambos lugares . En serio, ¿verdad que poco espacio en disco? Está bien, de verdad. Son pequeños programas JavaScript.
Instalarlo a nivel mundial, y luego enlace NPM café-script o el vínculo NPM expreso (si usted está en una plataforma que soporte enlaces simbólicos.) Entonces sólo tiene que actualizar la copia mundial para actualizar todos los enlaces simbólicos también.
La primera opción es la mejor en mi opinión. Simple, claro, explícito. La segunda es muy práctico si vas a volver a usar la misma biblioteca en un montón de diferentes proyectos. (Más en el enlace MNP en una futura entrega.)

># EXPRESS:
***

## Express en Linux:

Express es un módulo de node, así que lo instalamos con npm:

**$ sudo npm install -g express**

-g para instalarlo globalmente (para todo el sistema).
Ahora comprobamos nuestra instalación:

**$ express --verion**
**3.3.5(ejemplo)**

## EXPRESS en Windows:

Para instalar Express no tendremos que descargarnos nada, ya que la instalación la podremos realizar desde la misma consola.

- Vamos a entrar dentro de nuestra carpeta de node.js, de “C:\Program Files\nodejs”:

**cd C:\Program Files\nodejs**

Y ahí dentro vamos a ingresar lo siguiente:

**npm install -g express**

Listo, ya tenemos Express en nuestro sistema.

##EXPRESS en MAC Os X:

El express de herramientas de línea de comandos

Express es un módulo de proyecto, y una herramienta de línea de comandos, así que vamos a instalarlo en ambos lugares. Vamos a empezar con la instalación de forma global:

**$ npm install -g express**

Ahora que tenemos nuestro expreso herramienta de línea de comandos, vamos a usar eso para crear una aplicación Express:

**$ mkdir ~/Sites/bitchin-express-app**
**$ cd ~/Sites/bitchin-express-app**
**$ express -s -t jade**

