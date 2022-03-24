# Part 1 - INSTAL·LACIÓ SGBD MySQL Percona Server

## Adrián Montalbán

_Partim d'una maquina amb CentOS 7 minimal ja instal·lat._

***


1. Instalar el repositori de Percona

>yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
<img src="https://github.com/MNTAv1/BBDD/blob/main/2.png?raw=true" alt="Pas 1" title="Pas 1" />

>prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/3.png?raw=true" alt="Pas 1" title="Pas 1" />

2. Habilitar el repositori
>Executa la comanda: percona-release setup ps80
>>Prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/4.png?raw=true" alt="Pas 2" title="Pas 2" />

3. Instalar els paquets
>Executa la comanda: sudo yum install percona-server-server
>>Prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/5.png?raw=true" alt="Pas 3" title="Pas 3" />
<img src="https://github.com/MNTAv1/BBDD/blob/main/6.png?raw=true" alt="Pas 3" title="Pas 3" />

### Activar/Desactivar/Reiniciar el servidor MySQL
>Per activar el servidor MySQL: service mysql start  
>Per desactivar el servidor MySQL: service mysql stop  
>Per reiniciar el servidor MySQL: service mysql restart  
>>Per comprobar l'estat del servidor, executa la comanda: service mysql status
<img src="https://github.com/MNTAv1/BBDD/blob/main/7.png?raw=true" alt="Pas 4" title="Pas 4" />


### Realitzar la securització del servidor
Una vegada instal·lat el servidor, farem servir mysql_secure_installation per millorar la seguretat de l'instal·lació.  
  
>La contrasenya temporal de l'usuari root la trobarem a l'arxiu /var/log/mysqld.log:  
<img src="https://github.com/MNTAv1/BBDD/blob/main/contrasenya root.png?raw=true" alt="Pas 5" title="Passwd root" />

>Executem la comanda: mysql_secure_installation
>Després se'ns mostrarà informació sobre els nivells de seguretat de les contrasenyes. Escollim un.
>>Hem d'introduir una nova contrasenya que compleixi amb els paràmetres. Si volem introduir la contrasenya "patata" no podrém, ja que el nivell de seguretat "0" ja demana una longitud de 8 caràcters.

### Arrancar / Verificar Status / Apagar servei de la base de dades
Per Arrancar / Verificar Status / Apagar hem de fer servir les seguents comandes:
>Arrancar --> "service mysql start"  
>Verificar Status --> "service mysql status"  
>Apagar --> "service mysql stop"

### Trobar arxiu de configuració
L'arxiu de configuració del SGBD Percona Server és el següent:
>my.cnf

Es troba a la següent ruta:
>/etc/my.cnf


### AutoLogin client MySQL
1. Crear l'usuari  
>Crear l'usuari a la maquina local: useradd asix  
>><img src="https://github.com/MNTAv1/BBDD/blob/main/useradd asix.png?raw=true" alt="Pas 6" title="Useradd" />  
  
>Establir la seva contrasenya: passwd asix
>S'ha d'introduir dues vegades la nova contrasenya per confirmar.  
>><img src="https://github.com/MNTAv1/BBDD/blob/main/passwd asix.png?raw=true" alt="Pas 7" title="Passwd_asix" />

2. Crear l'usuari a Mysql
>Iniciar el client de MySQL amb la comanda: mysql -u root -p  
>>Introduim la contrasenya.  
  
>Cambiar la politica de seguretat del password amb la sentencia MySQL:  
>>SET GLOBAL validate_password.policy = LOW;  
  
>També modifiquem la longitud requerida amb la sentencia MySQL:  
>>SET GLOBAL validate_password.length = 6;  
  
>Finalment creem l'usuari amb la sentencia MySQL:  
>>CREATE USER 'asix'@'localhost' IDENTIFIED BY 'patata';  
<img src="https://github.com/MNTAv1/BBDD/blob/main/usuari mysql.png?raw=true" alt="Pas 8" title="User_mysql" />  
  
3. Configurar l'AutoLogin  
>Obrir l'arxiu de configuració /etc/my.cnf i afegim les següents linies:
>>[client]
>>user = asix
>>password = patata  
  
>Obrir l'arxiu /etc/sudoers i afegim la següent linia sota el text "## Allow root to run any commands anywhere":
>>asix    ALL=(ALL)    ALL  
  
<img src="https://github.com/MNTAv1/BBDD/blob/main/autologin.png?raw=true" alt="Pas 9" title="Autologin" />

### Cambiar port MySQL
>Ens dirigim a l'arxiu /etc/my.cnf 
>>Hem de modificar la seguent entrada:
>>port = 3306  
>Podem escollir el port que volem.  
>>Exemple: port = 33306  
  
  
  
### Webgrafía
https://www.sapalomera.cat/moodlecf/mod/resource/view.php?id=28715
https://access.redhat.com/solutions/228883
https://access.redhat.com/solutions/253273
https://www.percona.com/doc/percona-server/8.0/installation/yum_repo.html