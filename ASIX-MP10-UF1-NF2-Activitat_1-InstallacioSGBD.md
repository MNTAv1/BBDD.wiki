# Part 1 - INSTAL·LACIÓ SGBD MySQL Percona Server

## Adrián Montalbán

_Partim d'una maquina amb CentOS 7 minimal ja instal·lat._

***


1. Instalar el repositori de Percona

>sudo yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
<img src="https://github.com/MNTAv1/BBDD/blob/main/2.png?raw=true" alt="Pas 1" title="Pas 1" />

>prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/3.png?raw=true" alt="Pas 1" title="Pas 1" />

2. Habilitar el repositori
>Executa la comanda: sudo percona-release setup ps80
>>Prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/4.png?raw=true" alt="Pas 2" title="Pas 2" />

3. Instalar els paquets
>Executa la comanda: sudo yum install percona-server-server
>>Prem **s** quan ho demani
<img src="https://github.com/MNTAv1/BBDD/blob/main/5.png?raw=true" alt="Pas 3" title="Pas 3" />
<img src="https://github.com/MNTAv1/BBDD/blob/main/6.png?raw=true" alt="Pas 3" title="Pas 3" />

### Activar/Desactivar/Reiniciar el servidor MySQL
>Per activar el servidor MySQL: sudo service mysql start  
>Per desactivar el servidor MySQL: sudo service mysql stop  
>Per reiniciar el servidor MySQL: sudo service mysql restart  
>>Per comprobar l'estat del servidor, executa la comanda: sudo service mysql status
<img src="https://github.com/MNTAv1/BBDD/blob/main/7.png?raw=true" alt="Pas 4" title="Pas 4" />


### Realitzar la securització del servidor
Una vegada instal·lat el servidor, farem servir mysql_secure_installation per millorar la seguretat de l'intal·lació.

>Executem la comanda: mysql_secure_installation
>Després se'ns mostrarà informació sobre els nivells de seguretat de les contrasenyes. Escollim un.
>>Hem d'introduir una nova contrasenya que compleixi amb els paràmetres. Si volem introduir la contrasenya "patata" no podrém, ja que el nivell de seguretat "0" ja demana una longitud de 8 caràcters.

### Arrancar / Verificar Status / Apagar servei de la base de dades
Per Arrancar / Verificar Status / Apagar hem de fer servir les seguents comandes:
>Arrancar --> "sudo service mysql start"  
>Verificar Status --> "sudo service mysql status"  
>Apagar --> "sudo service mysql stop"

### Trobar arxiu de configuració
L'arxiu de configuració del SGBD Percona Server és el següent:
>my.cnf

Es troba a la següent ruta:
>/etc/my.cnf


### Cambiar port MySQL
Ens dirigim a l'arxiu /etc/my.cnf 
>Hem de modificar la seguent entrada:
port = 3306  
>Podem escollir el port que volem.  
Exemple: port = 33306
