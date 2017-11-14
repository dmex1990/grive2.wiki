¡Bienvenido a la página principal del proyecto Grive2!

El objetivo de este proyecto es proporcionar una implementación de fuente abierta independiente del cliente de Google Drive 
para GNU / Linux. Utiliza la API REST de Google Drive para hablar con el servicio de Google Drive. 
El código está escrito en C ++ estándar.

Grive2 es la bifurcación del «Grive» abandonado original ( https://github.com/Grive/grive ) 
con soporte adicional para la nueva API de Drive REST (la versión original utilizaba el «API de lista de documentos» 
que ahora está cerrado) y algunas características nuevas, por ejemplo, sincronización parcial.

El código fuente de Grive2 se lanza bajo GPLv2. 

* 1 características
* 2 Limitaciones
* 3 Instalación
*     3.1 Obtenga dependencias
*     3.2 Desarrollar el paquete Debian
*     3.3 Fuentes de descarga
*     3.4 CMake
*     3.5 Construir e instalar
*     3.6 Actualizaciones 

* 4 Uso
*     4.1 Respaldo
*     4.2 Primera ejecución
*     4.3 Sincroniza
*     4.4 Opciones de línea de comando 

* 5 Informar de errores
* 6 TODO
* 7 Historial de versiones
*     7.1 Grive2 v0.5 (inédito)
*     7.2 Grive2 v0.4.2
*     7.3 Grive2 v0.4.1
*     7.4 Grive2 v0.4.0
*     7.5 Grive v0.3.0 

* 8 Contribuyendo
* 9 Lista completa de contribuyentes

# **Caracteristicas**
Grive2 puede sincronizar dos lados entre Google Drive y el directorio local: puede descargar y cargar archivos modificados, crear directorios nuevos y mover archivos borrados a la papelera.

Ejecución en seco: puede ver qué acciones desea realizar Grive2 con sus archivos sin realmente realizarlos 
(opción de ejecución directa).
Puede seleccionar un único subdirectorio para sincronizar con la opción '-s subdir' o puede excluir algunos archivos de 
la sincronización con la opción '--ignore <regexp>'. <regexp> tiene sintaxis de regexp perl y se compara con la ruta 
relativa local dentro del directorio raíz sincronizado. Tenga en cuenta que Grivel recuerda el valor de ignorar / -s, así que llame grive -ignore '' si desea sincronizar toda la raíz después de sincronizar un único subdirectorio.

**# Limitaciones**

Las siguientes características no están planificadas para ser compatibles en el futuro cercano. 
La razón principal es que Google Drive admite muchas más características que un sistema de archivos local. 
No es fácil / factible / práctico imitar todo en Google Drive a un directorio en una computadora.

Ver también las preguntas frecuentes para la razón de ser detrás de ellos.

Carpetas / archivos con múltiples padres
La estructura de un Google Drive no está exactamente organizada en una jerarquía. 
Es más similar a una red interconectada unida a un único punto raíz (citado de la referencia API). 
Obviamente, los archivos y directorios en el sistema de archivos tienen solo un padre. Por lo tanto, 
esta característica no puede implementarse muy fácilmente. 

Carpetas / archivos con '/' en nombre
'/' es el separador de directorio y no se puede usar en nombres de archivo. 

Múltiples carpetas / archivos con el mismo nombre
El comportamiento actual de Grive2 no está definido con dichos archivos. 

Descarga de documentos de Google
Esta característica no está implementada actualmente. Si la demanda es lo suficientemente grande, puede implementarse 
más tarde. Los parches son bienvenidos

**# Instalación**

Las siguientes son instrucciones para compilar desde la última fuente de «rama principal» y ejecutar `grive` en 
Debian / Ubuntu / Linux Mint.

## **Obtener dependencias**

Necesita obtener las bibliotecas de dependencia junto con sus paquetes de desarrollo (-dev o -devel): 
yajl 2.x
libcurl
STL (libstdc++)
libgcrypt
Boost (filesystem, program_options, regex, unit_test_framework and system)
expat

También hay algunas dependencias opcionales:
CppUnit (for unit tests)
libbfd (for backtrace)
binutils (for libiberty, required for compilation in OpenSUSE, Ubuntu, Arch and etc)

Y herramientas:
Git
CMake
C++ compiler (g++ or clang)
En una máquina Debian / Ubuntu / Linux Mint solo instale los siguientes paquetes:
sudo apt-get install git cmake build-essential libgcrypt11-dev libyajl-dev libboost-all-dev libcurl4-openssl-dev 
libexpat1-dev libcppunit-dev binutils-dev pkg-config zlib1g-dev

FreeBSD:

pkg install git cmake boost-libs yajl libgcrypt pkgconf cppunit libbfd


**## Desarrollar el paquete Debian**

El repositorio de origen ya contiene scripts de empaquetado de Debian.

Entonces, para construir el paquete Debian, instale dpkg-dev y ejecute dpkg-buildpackage -j4 
en el directorio fuente. * El paquete .deb se generará en el directorio principal. 

## **Descargar fuentes**
Cualquiera de las compras con git: git clone https://github.com/vitalif/grive2
O descargue un archivo ZIP y descomprímalo en algún directorio. 

## **CMake**

Ahora que se encuentra en el subdirectorio "grive2" del código fuente 
(después de 'cd / path / to / yourGriveSourceCodeDir / grive2'), en el indicador escriba: 

mkdir build
cd build
cmake ..

* tenga en cuenta el doble período (..) como el argumento para cmake, para denotar el directorio principal.
* Debería obtener un mensaje de éxito como: "- Los archivos de compilación se escribieron en: / your / dir"
* No lo ejecute con sudo: el acceso a la raíz no es necesario para la construcción

## **Construir e instalar**

En el prompt escriba: 
make -j4

Recibirás muchos mensajes y, con suerte, un mensaje de éxito: "[100%] Objetivo creado grive_executable". 
El archivo ejecutable en sí (llamado "grive") se colocará en el subdirectorio "grive".

A continuación, instálelo en el directorio binario del sistema (/ usr / local / bin de forma predeterminada) ejecutando:

sudo make install

## **Actualizaciones**

Para las actualizaciones posteriores, ejecutará `git pull` para obtener la última fuente y luego simplemente 
reconstruirla y volver a instalarla: 

cd /path/to/yourGriveSourceCodeDir/grive2
git pull
cd build
cmake ..
make -j4
sudo make install

* Echa un vistazo a este libro de git para obtener más información sobre git, si no sabes de qué se trata.

Tenga en cuenta que puede haber un retraso en la actualización del archivo (botón ZIP en la parte inferior derecha) 
en http://github.com/vitalif/grive2/ , y puede que no tenga la última información. Tirando de git asegura lo último.

# **Uso**

## **Apoyo**

Dado que grive aún es «beta» o «alfa», será mejor que conserves una copia de seguridad de tu directorio de google.
Primer intento

Cambia a tu directorio de sincronización de Google Drive y ejecuta grive -a :

cd / home / you / yourGoogleDrive /
grive -a

* Nota La opción «-a» solo se necesita la primera vez que ejecuta grive.

Visite la URL que aparece, luego publique el código de autenticación dado (debe haber iniciado sesión en Google). 
Deberías recibir algunos mensajes que incluyen «Sincronización de archivos» ... ahora estás en ejecución.

## **Sincronizaciones**

Para sincronizar, debe ejecutar el programa manualmente (todavía no hay "vigilancia en tiempo real"). 
Cuando se le solicite, escriba: 

grive sync

Puede configurar un trabajo cron, si desea que esto se haga de forma regular.

###########################################################################################################################
#Opción corta ##### Opción larga ######################## Descripción #####################################################
#  -h         #####  --help      #### Produce mensaje de ayuda	    							  #
###########################################################################################################################
#  -v         #####  --version   #### Muestra la versión de Grive							  #
###########################################################################################################################
#  -a         #####  --auth      ####  Solicitud de token de autorización						  #
###########################################################################################################################
#  -p arg     ##### --path arg   #### Directorio raíz para sincronizar							  #
###########################################################################################################################
#  -s arg     ##### --dir arg    #### Subdirectorio único para sincronizar (recordado para las siguientes ejecuciones)    #
###########################################################################################################################
#   -V        #####  --verbose   #### Modo detallado. Habilite más mensajes de lo normal.				  #
###########################################################################################################################
#             ##### --log-http arg ## Registre todas las respuestas HTTP en este archivo para la depuración.		  #
###########################################################################################################################
#             ##### --new-rev    #### Crear nuevas revisiones en el servidor para los archivos actualizados.		  #
###########################################################################################################################
#   -d        ##### --debug      #### Habilitar mensajes de nivel de depuración. Implica -v.		                  #
###########################################################################################################################
#  -l arg     ##### --log arg    #### Establecer el nombre de archivo de salida de registro				  #
###########################################################################################################################
#   -f        ##### --force      #### Obligue a Grive a descargar siempre un archivo de Google Drive en lugar de cargarlo.#
###########################################################################################################################
#             ##### --dry-run    #### Solo detecta qué archivos se deben subir / descargar, sin realizarlos realmente.    #
###########################################################################################################################
#             #####  --ignore arg ### Perl RegExp para ignorar archivos (emparejado con rutas relativas, recordado para   #
#             #####               ### las siguientes ejecuciones).							  #
###########################################################################################################################


# **Informar errores**

Si obtiene algún tipo de "bloqueo" (conjunto de mensajes de error en la pantalla), 
ejecute grive con las siguientes opciones: 

grive -l log.txt --log-http http

Se crearán los archivos `log.txt` y` httpXXXX-XX-XX.XXXXXX.txt`. Tenga en cuenta que estos archivos pueden contener 
tokens de autenticación y contenido de archivos, así que edítelos antes de enviarlos.

Luego crea un problema en github: https://github.com/vitalif/grive2/issues/new y adjunta estos archivos. 

###########################################################################################################################
## **QUE HACER**
(Tal vez) Implementar «modo daemon» para la sincronización continua sin ejecutar grive muchas veces 
###########################################################################################################################

# **Historial de versiones**

Grive2 v0.5 (inédito)

Sincronización mucho más rápida y más correcta utilizando el tiempo de modificación local y la caché de suma de comprobación 
(similar al índice git)

Detección automática de movimiento / cambio de nombre, opción -m eliminada
La opción de fuerza funciona de nuevo

En lugar de bloquearse en las excepciones de sincronización, Grive dará una advertencia e intentará volver a sincronizar 
los archivos con errores durante la siguiente ejecución.

El soporte de revisión funciona nuevamente. Grive 0.4.x siempre creó nuevas revisiones para todos los archivos durante 
la sincronización, independientemente de la ausencia de la opción --new-rev. 

Grive2 v0.4.2

Opción para excluir archivos por perl regexp
Reimplementación del registro de respuesta HTTP para depuración
Utilice las cargas de varias partes (actualice los metadatos y los contenidos al mismo tiempo) para mejorar el rendimiento y la estabilidad
Corrección de errores
Opción simple para mover / cambiar el nombre de archivos y directorios, a través de `grive -m oldpath newpath` 
(por Dylan Wulf, wulfd1@tcnj.edu) 

Problemas conocidos:

La opción de fuerza no funciona como se documentó # 51 

Grive2 v0.4.1

Corrección de errores 

Grive2 v0.4.0

Primer lanzamiento de tenedor, por Vitaliy Filippov / vitalif at mail * ru

Soporte para la nueva API de REST de Google Drive (la antigua API de «Lista de documentos» está cerrada por Google el 20 
de abril de 2015)

Soporte REAL para sincronización parcial: sincroniza solo un subdirectorio con `grive -s subdir`
Refactorización importante: se eliminó una gran cantidad de código muerto, JSON-C ya no se usa, el código específico de la 
API se divide de no específico de la API

Algunas soluciones de estabilidad de Visa Putkinen https://github.com/visap/grive/commits/visa

Reduzca ligeramente el número de llamadas de sistema cuando lee archivos locales. 

Grive v0.3.0

Corrección de errores y lanzamiento de características menores. Errores arreglados:

# 93: incremento de conteo de referencia faltante en uno de los constructores de Json
# 82: vuelva a intentar el error HTTP 500 y 503
# 77: Se arregló un error donde Grive se estrelló en la primera ejecución. 

Nuevas características:

# 87: soporte para revisiones
# 86: sincronización parcial (contribuido por justin en tierramedia.com) que no es sincronización parcial, eso es solo soporte para especificar la ruta local en la línea de comando 

# **Contribuyendo**

Envíe solicitudes para contribuir aquí: https://github.com/vitalif/grive2/ 

Lista completa de contribuyentes

Mantenedores:

Vitaliy Filippov (vitalif * at * yourcmc.ru) 08.09.2013 - AHORA
Nestal Wan (me * at * nestal.net) 16.05.2012 - 05.03.2013
Matchman Green (match065 * at * gmail.com) 26.04.2012 - 20.06.2012 

Colaboradores:

Dylan Wulf (wulfd1 * at * tcnj.edu)
Visa Putkinen (visa.putkinen * at * reaktor.fi)
justin (justin * at * tierramedia.com)
Stephen Cox (stephencoxmail * en * gmail.com)
Jan Winkler (winkler * en * informatik.uni-bremen.de)
Caleb Maclennan (caleb * en * chiefworks.com)
Ben L (nightgunner5 * at * llamaslayers.net)
Georges Dubus (georges.dubus * at * compiletoi.net)
georg wiltschek (georg.wiltschek * en * gmail.com)
Erik Hardesty (dalingrin * en * gmail.com)
José Luis Segura Lucas (josel.segura * en * gmx.es)
LemonBoy (thatlemon * at * gmail.com)
manuken (jesus.bustos * en * adminlinux.org)
Eshwar Andhavarapu (gontadu * en * gmail.com)
Andrea Scarpino (andrea * en * archlinux.org)
Sunnywout (woutervdb97 * at * gmail.com)
Massimo Gengarelli (gengarel * en * cs.unibo.it)