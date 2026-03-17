# GoAnywhere MFT
## Installation

Prerequisite
1. root access
2. change SSH default port
3. selinux enabled
4. iptable configured

To get started see link [https://my.goanywhere.com/webclient/Login.xhtml](https://my.goanywhere.com/webclient/Login.xhtml).

Documentations and installer/upgrade file can be found here.

As of this writing JAVA11 is the minimum requirement, consider using OpenJDK build [https://www.azul.com/downloads-new/?package=jdk#zulu](https://www.azul.com/downloads-new/?package=jdk#zulu)

For fresh install jre is bundled with the install script.


```
#make installer executable
$chmod +x gamft.sh 

#install gamft
$./gamft.sh

#start gamft
$./goanywhere.sh start

```

Init or systemd can also be used to start after reboot.
```
#gamft.service

[Unit]
Description=GoAnywhere Service
After=network.target

[Service]
Type=forking
User=root
Group=root
WorkingDirectory=/usr/local/HelpSystems/GoAnywhere

ExecStart=/bin/sh goanywhere.sh start
ExecStop=/bin/sh goanywhere.sh stop
Restart=on-abort

StandardOutput=null
StandardError=null
TimeoutSec=300
SuccessExitStatus=143

```

## Upgrade
Prerequisite
1. root access
2. upgrade file from the goanywhere portal
3. check if there is sufficient disk space
4. check if there is active job in the dashboard

**_NOTE:_**  Make sure to read the documentation if there are config changes. 

```
#stop gamft service
$systemctl stop gamft.service 
#or
$./goanywhere.sh stop

#unzip upgrade file in the upgrader directory {inst_dir/upgrader}
$unzip gaupgrader.zip

#make upgrade script executable
$chmod +x gaupgrade.sh

#start upgrade 
./gaupgrade.sh

```

Post-upgrade; login to GoAnywhere Dashboard and verify:
1. gateway is connected
2. services are running
3. jobs and scheduler are running

# GoAnywhere Gateway
## Installation

Prerequisite
1. root access
2. change SSH default port
3. selinux enabled
4. iptable configured
5. public IP
6. DNS Record (optional)

To get started see link [https://my.goanywhere.com/webclient/Login.xhtml](https://my.goanywhere.com/webclient/Login.xhtml).

Documentations and installer/upgrade file can be found here.

Same with goanywhere mft installation but this time you need to supply local and public ip (dns record if available).

Gateway can be starded using init and systemd.
```
$/etc/init.d/gagatewayd start
$systemctl start gagatewayd 

```

## Upgrade
Prerequisite
1. root access
2. upgrade file from the goanywhere portal
3. check if there is sufficient disk space

Same with the MFT upgrade, download the upgrade file and put it in the upgrader directory. Update JRE and start the upgrade.

Start the service and make sure it is accessible outside and inside the domain.

# Backup
Prerequisite
1. rsync or rclone installed
2. mount a nfs or create ssh config for rsync 

Backup whole application directory.
```
$ rsync -aAXv /usr/local/HelpDesk/GoAnwhere/ {backup_dir}

```

A database backup can be created using GoAnywhere MFT. 


# Rollback
Prerequisite
1. Created a recent backup from the dashboard or use the latest database backup.
2. A folder backup is created every upgrade is done. Secure that directory.

Rename the folder in the current directory and copy the folder and file in the backup folder.
```
$ for f in $(find . -type f); do mv $f ${f}.bak; done
$ cp -r ./backup/upgradeXXX/* .
```

Copy and unzip the backup database (derby).

```
$ unzip goanywherexxxx.zip -d ./userdata/database/
``` 

# Logging and Monitoring

Syslog is enabled and configured to send to QRADAR. 

Monitoring is enabled in Zabbix. 

Template used are:
1. Linux Agent
2. HTTPS 8001
3. ICMP Ping
