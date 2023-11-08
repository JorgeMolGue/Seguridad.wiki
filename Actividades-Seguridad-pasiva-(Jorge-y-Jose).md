# Actividades
## Búsqueda de información con el fin de elaborar un diccionario de herramientas mencionadas en este tema, y de aquellos que resulten de la búsqueda de información, en el que se describan los siguientes elementos: descripción, http de descarga y http de tutorial/manual de uso, http de ejemplo de  aplicación/uso, otros aspectos.
## Dum
Es una herramienta propia de los sistemas operativos Linux/Unix para poder realizar copias completas de ficheros, la forma de uso es poner en el terminal
Dump /dev/disco que queramos copiar lo podemos usar para hacer un back up dentro de nuestro sistema 
## Restore
Es una herramienta de los sistemas operativos Linux/Unix su función es poder cargar la copia de seguridad que previamente hemos realizado con dump mediante el comando Restore –i –f backup
## Tar
Es una herramienta q viene instalada por defecto en los sistemas operativos Linux/Unix su función es unir el contenido de varios ficheros en un fichero común para usar este comando nos debemos aprender los parámetros con los que odemos realizar los diferentes volcados un ejemplo de uso es copiar un fichero en otro siguiendo esta estructura tar cvf fichero que queremos crear fichero que queremos copiar o unificar
## Amanda
Es una herramienta orientada a crear copias de seguridad de varios pc y guardarlas en un mismo servidor en red, necesitamos instalar Amanda   https://www.amanda.org/download.php
Una vez tenemos el software tenemos que realizar los backup a los pc que queramos guardar su configuración 
## Mondo
Es una herramienta para recuperar  licencias  sirve para todas las familias de Linux y su uso es muy fácil solo necesitamos instalar el software  http://www.mondorescue.org/downloads.shtml Y ejecutar el programa y el restaura las licencias del sistema
## Rsync
Es una herramienta multisistema que permite subir carpetas a un entorno de red y poder trabajar en ella desde varias máquinas no es necesaria instalación Necesitamos tener 2 ficheros y usar el comando rsync dir1/dir2 dentro de un sistema local par utilizar entre 2 sistemas remotos 
rsync -a ~/dir1 username@remote_host:destination_directory
## Cron
Es un programa que permite ejecutar comandos o script en un momento de tiempo específico se usa para tareas diarias de administración que no necesita la inspección rutinaria de un administrador no necesita instalación externa ya que es un demonio que solo necesitamos iniciarlo una vez o viene instalado por defecto para comprobar el estado usamos el comando /etc/init.d/crond status  si no esta iniciado usamos 
/etc/init.d/crond start 
## Testdisk
Es una herramienta multiplataforma para recuperar o reparar los discos de sistema y los discos de arranque necesitamos instalar esta herramienta 
https://www.cgsecurity.org/wiki/TestDisk_Download
La podemos usar en un sistema que tenga la unidad de disco dañada y necesitamos raparla o un sistema que no sea capaz de arrancar tratar de restaurar e disco para el arranque 




## Actividad 2 
Analiza y describe los sistemas biométricos que actualmente se
están utilizando, así como los estudios de implantación de
nuevas tecnologías respecto a este campo.

**Reconocimiento facial:** Es conveniente y no requiere contacto físico, lo que puede ser importante en situaciones donde la higiene es crítica.

**Escaneo de huellas dactilares:** Las huellas dactilares son únicas y relativamente estables en el tiempo, lo que hace que este sistema sea muy confiable.

**Escaneo de iris:** Los patrones de iris son altamente únicos y estables. Este sistema es muy preciso y no requiere contacto físico.

**Escaneo de voz:** La voz es única para cada individuo y puede ser una forma conveniente de autenticación, especialmente en aplicaciones de voz asistente y sistemas de reconocimiento de voz.

**Geometría de la mano:** La geometría de la mano es única para cada individuo y puede ser utilizada para sistemas de control de acceso y autenticación.


_**Estudios del campo Biométrico:**_

-Evaluación de precisión y confiabilidad.

-Experiencia del usuario y aceptación.

-Seguridad y vulnerabilidades.

-Privacidad y protección de datos.

Integración en sistemas existentes.

-Costos y beneficios.

-Factores culturales y éticos.

## Actividad 3
Analiza el asistente/herramienta de copias de seguridad con el programador de tareas, restauración de las copias de seguridad, puntos de
restauración, disco de reparación y reinicio del sistema en reparación/restauración en un entorno Windows 10 o 2019  windows 2019  server. Realiza el ejemplo pertinente que muestre la utilización de herramienta.

Tenemos que ir a configuración > Actualización y seguridad >copia de seguridad , agregamos una unidad donde se va a realizar la copia 
para restaurar estos archivos vamos a la sección de actualizar y seguridad y recuperación.
Crear un punto de restauración, seleccionamos la unida de disco y le damos a configurar y aceptamos para restaurar desde este punto vamos a la opcion restaura sistema y seguimos las instrucciones 

## Actividad 5 
Analiza, configura y prueba la herramienta de copia de seguridad Backup4all.

Primero tenemos que descargar el programa desde la pagina web oficial de descarga
https://www.backup4all.com/download.html
Una vez la tengamos instalado ejecutamos la aplicación y nos da a elegir al medio que queremos hacer la copia de seguridad
* local
* network
* online

![opciones_copia](https://github.com/JorgeMolGue/Seguridad/assets/146191304/db89930e-cf09-4b59-bd30-4acee51bf08a)

en mi caso voy a realizar una copia de seguridad local.
cuando seleccionamos la opción de copia de seguridad nos pide que especifiquemos el rango de la copia de seguridad si queremos que sea total, parcial, incremental,también podemos securizar la carpeta de la copia de seguridad ,mediante una contraseña 
 
![opcional](https://github.com/JorgeMolGue/Seguridad/assets/146191304/2640607f-37b2-434d-aff0-ce2c26d05ef2)

En la siguiente pestaña le podemos programar la frecuencia con la que queremos realizar la copia de seguridad podemos configurar varias copias de seguridad con diferentes momentos temporales por ejemplo una incremental cada dia una parcial cada semana y una total cada trimestre

![periodicidad de copias de seguridad](https://github.com/JorgeMolGue/Seguridad/assets/146191304/32d537d8-118d-472b-97db-59513d486163)

Una vez configurada la copia de seguridad podemos guardar la configuración y ejecutarla cuando la necesitemos o ejecutarla 

![comienzo copia](https://github.com/JorgeMolGue/Seguridad/assets/146191304/eb4e92f8-d971-4a06-a7af-753201d10113)

## Actividad 6
Configura y automatiza la copia de seguridad en un entorno linux de una
estructura de directorios. Utiliza para ello el comando tar y el servicio crond –
consideramos que la copia se realiza en el mismo equipo.

Crea el script de copia de seguridad.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/161c1ba2-5fe9-474d-ad59-76f49014c31b)


le damos permisos de ejecución 
chmod +x backup_script.sh

entramos con crontab -e para editar el archivo que ejecutara el script.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/9c31ff28-7d48-4b95-8ba1-87c4d4cb26b8)

Descomentamos la linea.

En este ejemplo, 0 2 * * * significa "a las 2:00 AM todos los días".

Guarda y cierra el crontab.

Ahora, tu sistema Linux realizará una copia de seguridad todos los días a las 2:00 AM utilizando el script que creaste con el comando tar.

Las rutas usadas son de pruebas (hay que colocar las rutas donde queramos guardar el script.
## Actividad 7
Configura y automatiza la copia de seguridad en un entorno linux de una estructura de directorios, considerando que la copia se realiza en otro equipo
linux/windows (host remote).

## actividad 9
Analizar, implementa, configura en un entorno linux la herramienta rsync.

Es una herramienta para copiar datos entre directorios tanto local como remotamente 
Para comenzar crearemos 2 directorios con unos archivos dentro 
y sincronizamos esos 2 directorios

![fusion](https://github.com/JorgeMolGue/Seguridad/assets/146191304/0c3f4fc7-903a-4022-a404-26bd668efcfd)

También podemos hacer conexiones remotas entre 2 máquinas  

con el comando rsync -a -avzh /ruta/ host2:ruta/
también se pueden hacer copias remotas por ssh
rsync -avzhe ssh admin@10.0.0.100:/backups/file001.log /var/log/.



## Actividad 10

Configura y automatiza la copia de seguridad en un entorno linux de una
estructura de directorios. Utiliza para ello el comando dd y el servicio crond –
consideramos que la copia se realiza en el mismo equipo-. Considerar distintos
programas de copia, cada uno de ellos con sus correspondientes momentos.

Sobre discos duros
Con esto clonaríamos el disco sda en sdb. (discos SATA):
sudo dd if=/dev/sda |pv| sudo of=/dev/sdb bs=1M

Con la opción bs=1M , se consigue que tanto la lectura como la escritura se haga en bloques de 1 megabyte

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/943bed55-6ba2-4b0b-9527-ab95549c91aa)

con el siguiente comando podemos copiar una imágen iso 

sudo dd if=ruta_de_la_imagen.iso of=/dev/sdX bs=4M status=progress





## Actividad 12

Configura y automatiza la copia de seguridad en un entorno
linux de una estructura de directorios. Utiliza para ello el comando
duplicity y el servicio crond – consideramos que la copia se realiza
en el mismo equipo-.

Instalamos duplicity si no lo tenemos instaaldo.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/6d7b54d7-7d10-4b78-926a-d342d90d371c)

Creanmmos script de copia de seguridad

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/1ab38109-f11f-4d00-a9fe-93ffe94e1413)

le damos permiso de ejecución.

entramos a crontab -e y añadimos la linea 

0 2 * * * /ruta/del/script/backup_script.sh

para que se ejecute todos los dias a las 2 AM

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/a24149bc-002b-46b8-9f9c-f1de20b35f09)
## actividad 13 
Cron es el programa que permite a usuarios de Linux poder automatizar los comandos o scripts
Es usado para acciones de administración que se realizan periódicamente 
Para empezar a usar cron tenemos que despertar al demonio 
En nuestro caso /etc/init.d/crond start y comprobar el estado  /etc/init.d/crond start
 
![status](https://github.com/JorgeMolGue/Seguridad/assets/146191304/4b9600bf-dfd9-42db-b2c6-2a297659738b)


Una vez tenemos el demonio iniciado tenemos que tener claro que el directorio /etc tiene creados unos directorios que indica el tiempo en el que se repite el script
 
![etc](https://github.com/JorgeMolGue/Seguridad/assets/146191304/553246c6-7532-4bae-a76a-c8b99a4a732a)

El modelo de script que tiene por defecto cron sería el siguiente 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/505fa35c-b1d5-4818-a2c6-b2857e7a54f2)

 
Como podemos apreciar acabamos de crear un script que necesitamos darle permisos para que los usuarios puedan ejecutarlos 
Comod permisos respaldo.sh
y añadirlo en alguno de los directorios dependiendo del nivel de periodicidad que el usuario necesite



## Actividad 14

Explica y ejercita las opciones más importantes de la herramienta
de clonación Clonezilla. Considera que la clonación se realiza en el mismo
equipo. Realiza la restauración con el fin de comprobar el proceso realizado.

Clonezilla es una herramienta poderosa para la clonación de discos y particiones en sistemas Linux.

### _Opciones Importantes de Clonezilla._

**Modo de Clonación.**

-Disco a Imagen de Disco (disk_to_image).

-Disco a Disco (disk_to_disk).

-Partición a Partición (part_to_part).

**Opciones de Dispositivos.**

-Dispositivo de Origen (Source).

-Dispositivo de Destino (Target).

-Opciones de Imagen.Guardar/Restaurar una Imagen (saveparts).

-Restaurar Disk-Info (restoreparts)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/b64cc80f-c4ea-4366-8094-9413ea525301)

Aceptamos

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/21e4fdb2-c289-4a06-a19e-89978a5c4d9b)

Uso el modo principiante (Para no liarla)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/95d87d5a-754a-44d7-83b8-2ddd23b821dc)

Elegimos la forma que queremos hacer la copia.

Ahora elegimos el disco duro local de origen.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/84450c47-cca4-4300-8be9-1dac91b031e0)


Lo que quieres que haga el pc cuando acabe la clonación lo podemos elegir.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/de5979bb-3437-492c-afcd-5eb984578888)

y ya se completaría la instalación sola.

## Actividad 20

Realiza la instalación de un Ubuntu con RAID X

cree 3 particiones una para el sistema y 2 mas los cuales van a hacer el raid 1

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/c3ceea88-5805-4879-97fa-d8e59e722343)

seleccionamos el disco donde vamos a instalar ubuntu y le ponemos le punto de montaje /boot

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/23be8660-7cd8-443c-bff2-16bf95dd526a)

Entramos en create raid por software

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/67f4a67c-8f96-44ea-97f7-7db5f2a7243e)

Seleccionamos los dos discos con los que vamos a hacer raid y el tipo de raid, en este caso raid 1

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/d3d854be-851d-4aa9-a4db-c58c735a284f)

Creamos una partición para la memoria swap del raid

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/23233954-7f9f-4eab-92de-63f6905f7cc6)

ahora creamos la raiz en la particion del raid

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/10fbf425-6f4a-4973-9cb5-151201e00b4b)

y en el espacio restante de la partición del raid creamos un espacio para nuestros datos

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/933f6016-7ab8-496e-b0b8-a13f2533ecf6)

Así quedarian las particiones

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/1095deef-e297-4d9c-a427-cf7f85bac946)

## Actividad 21
Instalamos openfiler desde la web oficial e insertamos la ISO q no hemos descargado en un virtualizador 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/3ed5d6d4-4a8c-4287-bba4-0423a6b8f165)

Para poder acceder al sistema vía web tenemos que reducir la versión mínima del tls

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/f1a6ec10-1263-463c-acdb-7038f5dd12d0)


Una vez tenemos configurado openfiler tenemos que añadir otro disco al sistema para poder crear un volumen 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/c463efbc-08d0-4e34-a0a3-1f1d067f90d9)

Una vez tenemos el disco nos dirigimos al apartado volúmenes y creamos un nuevo volumen 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/d21131bc-7074-4c7b-bf19-1e0ca0283c74)

Después de crear el volumen tenemos que acceder al apartado de servicios y activar el ftp server 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/28d2d786-abbf-48ca-8527-a9e389586d0f)

Tras realizar los pasos anteriores podemos conectarnos vía ftp al openfiler 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/edf13e53-4193-4ead-b129-acc81372a7fa)

## Actividad 22

Instalación y puesta en marcha de un sistema de
almacenamiento compartido SAN. Utilizar Openfiler.

instalamos openfiler (yo lo hago con virtualbox), no enseño toda la instalacion ya que es una instalacion normal, con la diferencia que nos dice, poner el adaptador de red en dhcp para que obtenga una ip por dhcp

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/b1942280-7ff6-40e8-a2ec-94db6a655be5)

Tras la instalación nos da una dirección IP para accedes a la configuracion desde un navegador web.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/fa020a93-e45b-4eef-bae8-abaa1076b989)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/6c2fdb1c-ed85-48e2-882f-296e22d2103c)

Creamos una partición raid

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/9f961144-b4bf-439b-8265-b3fbda1655d5)

añadimos a un grupo la particion creada 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/ba2633cc-52a5-4b32-9c1b-4e8f6e18533a)

Levantamos los servicios necesarios

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/36be89f9-0ba4-4d16-a4ef-d3799627516c)


configuramos iscsi targets

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/e6190744-9a48-4f74-b6f6-4c18db1e4143)

San montado en windows

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/4924043b-ba45-442a-9edd-f901d4dd2c4b)

san n montado en ubuntu

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/bba71135-3a08-4f05-915e-dca3c7fc5962)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/5864b5ac-fb0b-4e8d-b9bc-98574bfdcdc5)


![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/02bd0e93-608e-434e-a605-09c071def89f)




