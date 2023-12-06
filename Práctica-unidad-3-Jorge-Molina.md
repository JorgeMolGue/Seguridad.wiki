Actividad 2.- Configuración de Contraseñas Seguras en Windows y Linux.
Abrimos el programa ejecutar de Windows y escribimos “secpol.msc” y se nos abrirá las directivas de seguridad local.
 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/0ff67178-1de5-4896-b1c6-9d69ed6c4ecb)


Configura las políticas de complejidad de la contraseña.
Configura las opciones de complejidad.




Requisitos de longitud de contraseña.
Define la longitud mínima que deben tener las contraseñas.


Requisitos de historial de contraseñas.
Especifica la cantidad de contraseñas antiguas que deben mantenerse en el historial.




Requisitos de complejidad de contraseña.
Habilita esta opción para requerir que las contraseñas cumplan con ciertos criterios de complejidad, como contener caracteres en mayúsculas, minúsculas, números y caracteres especiales.
 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/7582c7cd-5809-45ec-87d3-b2e32c0df62c)








Imagen después de configurar lo hablado anteriormente.
 
![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/88d3aac7-22bd-49ce-8edc-0e587b7d1ef5)


Guarda los cambios
Una vez que hayas configurado las opciones según tus necesidades, cierra la Herramienta de directivas de seguridad local. Los cambios deberían aplicarse de inmediato.




Para la configuración en Ubuntu server 2022
Usamos el siguiente comando
Abre el archivo de configuración common-password:
sudo nano /etc/pam.d/common-password

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/bdfb2bcb-3141-4c44-9462-5ad48136049d)

 
Agregamos la línea
password requisite pam_pwquality.so retry=3 minlen=8 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1
retry=3: Indica que se permite un máximo de 3 intentos antes de bloquear la cuenta temporalmente.
minlen=8: Establece la longitud mínima de la contraseña en 8 caracteres.
ucredit=-1: Requiere al menos una letra mayúscula.
lcredit=-1: Requiere al menos una letra minúscula.
dcredit=-1: Requiere al menos un dígito.
ocredit=-1: Requiere al menos un carácter especial.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/b37b7b66-fead-435a-81dc-9d668b5772ae)



Reinicia el servicio de autenticación
sudo systemctl restart systemd-logind

Actividad 4- Ataques contra contraseñas
en Sistemas Windows

 Caso 1.- Utilizar alguna de las herramientas indicadas en el
tema para obtener las claves del fichero SAM de los usuarios de
un S.O. Windows.

Actividad 5.- Ataques contra
contraseñas en Sistemas Linux

1º Instalación de John the Ripper:
sudo apt-get install john

2º Ejecución de John the Ripper:
john archivo-de-contraseñas

3º Revisión de Resultados:
Puedes revisar el archivo john.pot para ver las contraseñas descifradas.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/56cf09d5-ca2b-46f4-927f-a843d7da8a2b)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/36dc7dda-dd29-4b2e-ba40-6200932f7839)



Actividad 6
Realiza un listado de este tipo de herramientas y analiza
la instalación y configuración de 2
congeladores.

Dicho Software fue diseñado específicamente para entornos informáticos de acceso público como escuelas.
Esto con la finalidad principal de poder ofrecer niveles de fortaleza al servicio que prestan los Equipos informáticos de dominio público donde los usuarios no siempre son cuidadosos y el uso de los mismos es alto.

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/af9b385e-5e31-4d47-8b8b-ca8c222f9462)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/6013c80e-2f52-4aa7-9793-8257be8455fd)

![image](https://github.com/JorgeMolGue/Seguridad/assets/146189148/3bc401ff-327e-4acc-84c9-fbe1e3792481)

Entre los beneficios ofrecidos por Horizon Datasys al usar Reboot Restore Rx en su versión Profesional, podemos encontrar los siguientes:

1º Dar una protección simple con un acceso no restringido.
Además de restaurar al reiniciar, Reboot Restore Rx Professional también puede restaurar en el cierre de sesión de un usuario, y también puede mantener un "espacio inmune" seguro para el almacenamiento de archivos y datos.

2º Restaurar Equipos rápidamente de forma flexible:
Restaurar al reiniciar, cerrar sesión, al final del día, cada hora, semana, mes, en cualquier horario fijo. Hasta configurar la aplicación para que se restaure automáticamente cuando la PC esté inactiva durante un período de tiempo establecido.

3º Dar un mayor nivel de Protección y Seguridad:
Reboot Restore Rx Professional ofrece un cifrado del tipo AES de 256 bits, que ofrece una enorme seguridad de que los Equipos gestionados de acceso público están bien protegidos contra cualquier intento involuntario o malicioso de realizar cambios en los mismos.

4º Proveer un espacio de almacenamiento persistente o inmune:
Reboot Restore Rx Professional permite crear o establecer un espacio de disco virtual para guardar archivos y carpetas para que los usuarios puedan guardar sus archivos y carpetas para su almacenamiento permanente, manteniéndolos exentos del proceso de restauración.

Listado de aplicaciones:
-DEEP FREEZE.
-REBOOT RESTORE RX.
-TOOLWIZ TIME FREEZE.
-SMARTSHIELD

Para windows:
-Clean Slate de Fortres Grand.
-SafeShield de Filestream.
-Rextore de Crucial Solutions.
-Shadow Defender de SD.

para Mac OS
-Deep Freeze.
-SmartShield.

Linux:
-Dafturn Ofris de Deffa.
-FSProtect de V13.
-Lethe de Lihuen.


Actividad 7: GRUB.

a) Protege con contraseña el GRUB, para que no se pueda ejecutar secuencia de comandos, como root, en el arranque.

Editar el archivo de configuración de GRUB:
-/etc/default/grub en sistemas basados en Debian o en /etc/grub.conf o /boot/grub/grub.conf en sistemas basados en Red Hat.

Configurar la contraseña:
GRUB_HIDDEN_TIMEOUT=0 para evitar que se muestre el menú de GRUB.
GRUB_TIMEOUT_STYLE=hidden para ocultar el tiempo de espera. 
Luego, agrega la línea GRUB_PASSWORD=nombre_del_archivo para especificar el archivo que contendrá la contraseña.

GRUB_HIDDEN_TIMEOUT=0
GRUB_TIMEOUT_STYLE=hidden
GRUB_PASSWORD=/ruta/al/archivo-de-contraseña

Generar el archivo de contraseña:
grub-mkpasswd-pbkdf2

Se almacenará en el archivo especificado en GRUB_PASSWORD. Esto generará un hash de contraseña que deberás copiar y pegar en el archivo.

Actualizar la configuración de GRUB:
sudo update-grub

Reiniciar el sistema:
sudo reboot
