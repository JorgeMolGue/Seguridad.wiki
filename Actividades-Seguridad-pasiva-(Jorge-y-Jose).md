# Actividades
## Búsqueda de información con el fin de elaborar un diccionario
de herramientas mencionadas en este tema, y de aquellos que
resulten de la búsqueda de información, en el que se describan
los siguientes elementos: descripción, http de descarga y http de
tutorial/manual de uso, http de ejemplo de aplicación/uso, otros
aspectos.
### Dump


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

## Actividad 10

Configura y automatiza la copia de seguridad en un entorno linux de una
estructura de directorios. Utiliza para ello el comando dd y el servicio crond –
consideramos que la copia se realiza en el mismo equipo-. Considerar distintos
programas de copia, cada uno de ellos con sus correspondientes momentos.

Creamos 3 scripts para generar los diferentes scripts en momentos diferentes.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/88d38852-9f10-4484-8505-0e39d7ac95c0)

como el script mostrado, realizamos 3 scripts.

le damos permisos de ejecución con chmod.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/6d1ee3a3-6513-42cf-a8d9-300fcbf5f281)


Esto ejecutará los scripts de copia de seguridad a las 2:00 AM, 4:00 AM y 6:00 AM respectivamente, todos los días.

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


## Actividad 14

Explica y ejercita las opciones más importantes de la herramienta
de clonación Clonezilla. Considera que la clonación se realiza en el mismo
equipo. Realiza la restauración con el fin de comprobar el proceso realizado.



