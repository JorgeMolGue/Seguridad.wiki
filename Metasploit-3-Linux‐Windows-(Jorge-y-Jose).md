_**#Vulnerabilidades en Ubuntu utilizando Kali mediante samba.**_

##Comandos utilizados desde Kali.

 Primero miramos que ip tiene nuestra máquina metasploit de Ubuntu

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/59d0e01f-69f8-404c-b223-069485e28fa1)

 Ingresamos desde Kali a una terminal y ejecutamos el comando msfconfig para iniciar el framework de metasploit.
 Después ingresamos el siguiente comando para conectarnos a la máquina de Ubuntu mediante su ip.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/92570c5c-94c6-4827-85c7-2df357a89611)


 En la siguiente captura explomatos la vulnerabilidades accediendo al ubuntu mediante exploit.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/940498a1-4eb6-4d4d-87fe-62b388e37c36)
`
## Otra vulnerabilidad de ubuntu. Vulnerabilidad unrealircd
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/a14863d3-6165-4430-a57b-09f40581e29b)

 Seleccionamos el exploit.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/97c5e310-d3e2-49be-8176-f3869dee9368)

 Configuramos el payload con la ip de la maquina que vamos a atacar y con la ip de la maquina que vamos a usar para atacar.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/8c7d620e-1795-4c77-bfb8-3cf99cc7cef6)

 Mediante el comando run se hace al ataque automático y accederíamos al ubuntu que estamos atacando.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/117b69dc-b0ac-4b96-9a70-66c7af3ed590)

 Demostracion de un listado del ubuntu que hemos atacado, desde dentro.
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/2b76cca3-afca-43bc-aefd-2c88677d09c8)



**_# Vulnerabilidades en Windows utilizando Kali_**
### Primero miramos la dirección ip de nuestro servidor de Windows
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/cf2c965d-58d6-4976-9cbd-a4f5a766566a)
### Comprobamos la conectividad entre las maquinas 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/25736fc8-149d-4512-81fc-a49aef42b9cb)
### Con el comando nmap y los siguientes parámetros
   nmap -p -sV -Sc -oA ruta del archivo dirección ip sistema que queremos analizar
     * -p  --> Escanea todos los puertos desde el 1 hasta el 65535
     * -sV --> Detecta la versión de los servicios en los puestos q están abiertos
     * -sC --> Ejecuta un script que detecta las vulnerabilidades de os puertos abiertos 
     * -oA --> Indicar que nos guarde el análisis en un archivo

Usamos el comando  sqlmap -u "http://192.168.1.115" --batch --dbs --level 2 --risk bbdwin (archivo donde se guardan los análisis ) 

![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/fc642fdb-ead9-471e-989e-8527ec76cab8)

## realizar el 1º ataque para explotar las vulnerabilidades

ejecutamos el comando msfconsole entramos a la consola de metasploit 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/b30290e2-34c4-4012-b101-910280436812)
entremos en el exploit y miramos las opciones
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/d8002f2c-2050-487b-9124-49a8e4e6ab69)
Seleccionamos el host que se va a producir el ataque 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/559221d3-11d5-4671-8ae6-8a155aafc3a7)
ejecutamos el exploit con el comando exploit 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/aa2a5248-0138-40dd-bd99-775183a13d81)


## Siguiente vulnerabilidad 
volvemos a acceder a la consola 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/b30290e2-34c4-4012-b101-910280436812)
ejecutamos el exploit
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/ea534f5d-22fd-465e-b7c5-0bf370bbabbe)
configuramos los payload
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/6dbb34bc-a2a5-4171-9099-d40145a86870)
seleccionamos el cliente que va a ser atacado 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/a90ba13d-a906-4ccb-bf35-079dc6ce3c88)
Ejecutamos el exploit con el comando exploit
![image](https://github.com/JorgeMolGue/Seguridad/assets/146191304/61591572-0f2d-4b4b-aadb-aa9e73a43261)











