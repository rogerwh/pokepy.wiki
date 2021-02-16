# Instalacion & Configuracion de Percona XtraBackup en Ubuntu 18.04 para MySQL 5.7

- Instalar Percona 2.4
- Crear Usuario y Asignar Permisos
- Crear Hot Backups
- Preparando un Backup para ser Restaurado
- Backup y Crontab
- Eliminar archivos Backup

## Instalar Percona 2.4

La información fue obtenida de la Documentación Oficial de [Percona](https://www.percona.com/doc/percona-xtrabackup/2.4/installation/apt_repo.html)

Descargamos el archivo .deb de Percona:
    
    wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb

Ejecutamos el siguiente comando. Esto creará archivos que apunten a los repositorios de percona utilizando el ejecutable que descargamos anteriormente:

    sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb

Podemos ver esos archivos .list en la siguiente ruta:

    /etc/apt/sources.list.d

Instalamos Percona-Xtrabackup:

    sudo apt-get install percona-xtrabackup-24

Comprobamos la version:

    xtrabackup --version

## Crear Usuario y Asignar Permisos

    sudo mkdir -p /etcs/xtrabackup/

Ingresamos a la consola de MySQL y creamos el usuario que hara los backups:

    CREATE USER 'backupuser'@'localhost' IDENTIFIED BY 'backuppassword';
    GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO 'backupuser'@'localhost';
    FLUSH PRIVILEGES;

## Crear Hot Backups

Crear para una sola base de datos

    sudo xtrabackup --backup --user=<username> --password=<password> --databases='ahkin3' --target-dir=/etcs/xtrabackup/

**NOTA: HACER EL XTRABACKUP DE UNA SOLA BASE DE DATOS SOBRE UN SERVIDOR QUE TIENE OTRAS BASES DE DATOS, AFECTA LAS TABLAS DE LA BASE DE DATOS "mysql" POR LO QUE NO ES RECOMENDABLE HACERLO**

Para todas las bases de datos

    sudo xtrabackup --backup --user=<username> --password=<password> --target-dir=/etcs/xtrabackup/

## Preparando un Backup para ser Restaurado

Preparar el backup:

    sudo xtrabackup --prepare --target-dir=/etcs/xtrabackup/

Nos posicionamos donde se encuentra el respaldo:

    cd /etcs/xtrabackup/

Detener mysql:

    sudo systemctl stop mysql

Hacemos el rsync:

    sudo rsync -rvt --exclude 'xtrabackup_checkpoints' --exclude 'xtrabackup_logfile' ./ /var/lib/mysql

Cambiamos permisos a la carpeta de mysql
    
    sudo chown -R mysql:mysql /var/lib/mysql/

En caso de que ocurra el error "Plugin 'auth_socket' is not loaded” puede agregarse manualmente al archivo my.cnf: https://stackoverflow.com/a/54072297/7144445

#### Backup Normal

Podemos crear un script via Crontab para programar Backups. Debemos crear un archivo bash ejecutable primero siendo root:

   --- AGREGAR INFORMACION

Creamos la carpeta en donde se guardaran los backups:

    mkdir -p /etcs/xtrabackup/
    mkdir -p /etcs/xtrabackup/tar_files

Puede mandarse a ejecutarse para probar su funcionamiento:

    ./xtrabackup-backup.sh

Para ver el tamaño de la carpeta a la que se le hizo el tar puede usarse:

    sudo du -hs /path/to/folder

Tambien debemos crear un archivo de log:

    sudo touch xtrabackup-info.txt


#### Backup Incremental

Para este caso deberemos agregar dos archivos. Uno donde se creara el backup base y el segundo donde se creara el experimental.

Crearemos los archivos:

    touch xtrabackup-base.sh
    touch xtrabackup-incremental.sh
    touch xtrabackup-incremental-prepare.sh
    touch xtrabackup-send.sh

Concedemos permisos de ejecucion:

    chmod 744 xtrabackup-base.sh
    chmod 744 xtrabackup-incremental.sh
    chmod 744 xtrabackup-incremental-prepare.sh

Tambien debemos crear el archivo log para estos archivos ejecutables y asignar permisos:

    touch xtrabackup-base-info.txt
    touch xtrabackup-incremental-info.txt
    touch xtrabackup-incremental-prepare-info.txt

    chmod 666 xtrabackup-base-info.txt
    chmod 666 xtrabackup-incremental-info.txt
    chmod 666 xtrabackup-incremental-prepare-info.txt

Creamos las carpetas:

    mkdir -p /etcs/xtrabackup/incremental

Editamos el **primer archivo**

    nano xtrabackup-base.sh

y agregamos lo siguiente:

    #!/bin/bash
    DATE=`date "+%Y-%m-%d"`
    BDIR="/etcs/xtrabackup/incremental"
    USER="xtrabackup-user"
    PASS="xkpj3@my"
    FILE_INFO="~/xtrabackup/xtrabackup-base-info.txt"

    # Para enviar los archivos | Se descomenta si se envian a otro servidor
    # SERVER=nyc.wisphub.net
    # BACKUP_PATH=/etcs/respaldos-s10

    echo "#### Iniciando xtrabackup Base para Incremental----->  $(date) ####" >> $FILE_INFO

    # Se crea carpeta
    sudo mkdir -p $BDIR/$DATE/0
    
    # Se ejecuta experimental
    sudo xtrabackup --backup --user=$USER --password=$PASS --target-dir=$BDIR/$DATE/0/

    echo "#### Terminando xtrabackup Base ----->  $(date) ####" >> $FILE_INFO

    # se crea un archivo con el contador del incremental
    sudo touch $BDIR/$DATE/incremental_count.txt
    echo 1 > $BDIR/$DATE/incremental_count.txt

    # Descomentar para enviar
    # echo "#### Enviando archivos de la carpeta $BDIR/$DATE a $SERVER ----->  $(date) ####" >> $FILE_INFO
    # su respaldos -c "scp -i ~/.ssh/id_rsa -P 270 -r $BDIR/$DATE ahkin_server@$SERVER:$BACKUP_PATH"
    # echo "#### Terminando de enviar archivos -----> $(date) ####" >> $FILE_INFO

    echo #################### Terminando Ejecucion de Backup Base para Incremental ################### >> $FILE_INFO

Se crea un archivo llamado **incremental_count.txt** en donde se escribe el numero 1, el cual nos servira como contador para las carpetas del xtrabackup incremental.

Editamos el **segundo archivo** 

    nano xtrabackup-incremental.sh

y agregamos lo siguiente:

    #!/bin/bash
    timestamp=`date "+%Y-%m-%d_%H-%M-%S"`
    DATE=`date "+%Y-%m-%d"`
    BDIR="/etcs/xtrabackup/incremental"
    USER="xtrabackup-user"
    PASS="xkpj3@my"
    FILE_INFO="~/xtrabackup/xtrabackup-incremental-info.txt"

    # Para enviar los archivos
    SERVER=nyc.wisphub.net
    BACKUP_PATH=/etcs/respaldos-s10/$DATE

    echo "#### Iniciando xtrabackup Incremental ----->  $(date) ####" >> $FILE_INFO

    # Creamos la variable del entorno en base al incremento en el que se encuentra
    read COUNT < $BDIR/$DATE/incremental_count.txt

    LAST_FOLDER=$(($COUNT - 1))

    sudo xtrabackup --backup --user=$USER --password=$PASS --target-dir=$BDIR/$DATE/$COUNT --incremental-basedir=$BDIR/$DATE/$LAST_FOLDER

    echo "#### Terminando xtrabackup Incremental ----->  $(date) ####" >> $FILE_INFO

    echo $(($COUNT + 1)) > $BDIR/$DATE/incremental_count.txt

    echo #################### Terminando Ejecucion de Backup Incremental ################### >> $FILE_INFO

    # Asignamos permisos
    chmod 777 -R $BDIR/$DATE

    # Descomentar para enviar
    # echo "#### Enviando archivos de la carpeta $BDIR/$DATE a $SERVER ----->  $(date) ####" >> $FILE_INFO
    # su respaldos -c "scp -i ~/.ssh/id_rsa -P 270 -r $BDIR/$DATE ahkin_server@$SERVER:$BACKUP_PATH"
    # echo "#### Terminando de enviar archivos -----> $(date) ####" >> $FILE_INFO

Editamos el **tercer archivo**

    nano xtrabackup-incremental-prepare.sh

El cual se encargara de unificar las partes incrementales y crear y agregamos lo siguiente:

    #!/bin/bash
    timestamp=`date "+%Y-%m-%d_%H-%M-%S"`
    DATE=`date "+%Y-%m-%d"`
    BDIR="/etcs/xtrabackup/incremental"
    USER="xtrabackup-user"
    PASS="xkpj3@my"
    FILE_INFO="~/xtrabackup/xtrabackup-incremental-prepare-info.txt"
    INCREMENT_BASE_DIR=0

    echo "#### Preparando el Backup Incremental Base ----->  $(date) ####" >> $FILE_INFO

    # Preparamos el backup base (En este caso en la carpta 0)
    sudo xtrabackup --prepare --apply-log-only --target-dir=$BDIR/$DATE/$INCREMENT_BASE_DIR

    echo "#### Terminando el Backup Incremental Base ----->  $(date) ####" >> $FILE_INFO

    # Obtenemos el valor del contador que se encuentra en este archivo. Ejemplo: 5
    read COUNT < $BDIR/$DATE/incremental_count.txt

    # Si deseamos restaurar unicamente hasta cierta hora del dia, simplemente descomentamos este apartado de la variable COUNT
    # El valor sera un digito, el cual sera el nombre de la carpeta hasta donde querramos restaurar.
    # COUNT=2

    # Hacemos un loop para convertir esa cantidad de veces el xtrabackup
    LIMIT=$(($COUNT-2))
    for i in $(seq $LIMIT)
        do
            echo "#### Agregando incremental $i al xtrabackup base ----->  $(date) ####" >> $FILE_INFO

            sudo xtrabackup --prepare --apply-log-only --target-dir=$BDIR/$DATE/$INCREMENT_BASE_DIR --incremental-dir=$BDIR/$DATE/$i

            echo "#### Terminando incremental $i al xtrabackup base ----->  $(date) ####" >> $FILE_INFO
        done


    # Crear archivo tar.gz | Descomentar para usar
    # echo "#### Creando archivo tar ----->  $(date) ####" >> $FILE_INFO
    # sudo tar -czvf $BDIR/tar_files/backup.$DATE.tgz $BDIR/$DATE/0 

    # Eliminar carpeta | descomentar para usar
    # echo "#### Eliminando carpeta de backup $BDIR/backup.$timestamp ----->  $(date) ####" >> $FILE_INFO
    # sudo rm -rf $BDIR/$DATE/ 

    echo "#################### Terminando Ejecucion de Backup ####################"

**Lo agregamos al crontab de sudo**:

    sudo crontab -e

    1 0 * * * /home/rogerarjona/xtrabackup-base.sh
    10,40 * * * * /home/rogerarjona/xtrabackup-incremental.sh

Podemos ver que se ejecute con el siguiente comando:   

    sudo service cron status

## Eliminar archivos Backup

En los servidores en los cuales llegan los backups, debemos borrar los archivos tar que llevan mas de 5 dias en el, puesto que ocupan espacio.

Siendo root, crearemos el siguiente archivo

    touch delete-backup-script.sh

Al editarlo agregamos lo siguiente

    #!bin/bash
    FILE_PATTERN=backup.\*
    FILE_PATH=/mnt/disco_2/etcs/ahkin-BD/

    find $FILE_PATH -name $FILE_PATTERN -ctime +5 -exec rm {} \;

Asignamos permisos de ejecucion:

    chmod 766 delete-backup-script.sh


## Descomprimir Archivo Backup

    tar -xvzf /path/to/file

