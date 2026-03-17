**_NOTE:_**  As of this writing please use podman as RHEL and Oracle Linux has ended support for docker. 


# Installation
Add docker-ce repository, refresh repo and install using yum or dnf.

```
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
$ yum install docker-ce docker-ce-cli containerd.io 
```

Start Service 

`$ systemctl enable --now docker`

# Upgrade 
Use package manager to upgrade.

# Run - Deploy
To get started lets run a simple nginx webserver.

`$ docker run --name some-nginx -d -p 8080:80 nginx:latest`

When deploying multiple container it is advisable to use a **docker-compose** tool. 

Using docker compose you can also define the **network or namespace**. 

### Network
To create a manual virtual network use this command.

```
$ docker network create "network"
```

### Volume
You can manually mount a volume by creating a specific directory or dynamically assign it.
```
# manual mount to a directory
/var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro

#dynamic assign
volume_data:/var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro

```

### Port Forwarding
To port forward a port from container to host, here is the format.

`host:container`

```
ports:
   - '3306:3306'
```

### Image
Images can be find in public registry like dockerhub and opensuse registry.

It can be define using the registry name plus the tag/version.

`image: nginx:latest`

### Environmental Variable
Variable can be set directly to the compose file or run command but it is insecure in a production environment.

The address this you can use .env file.

```
#direct way
$ docker run --name some-nginx -d -p 8080:80 -e NGINX_HOST=foobar.com some-content-nginx

environment:
      - MYSQL_USER=zabbix
      - MYSQL_DATABASE=zabbixdb

#.env file
env_file:
      - ./.env_proxy
```

Sample .env file.

```
ZBX_HOSTNAME: muzabpprx01
ZBX_SERVER_HOST: auatiapp01.amkor.com
DB_SERVER_HOST: muzabpsql01.my.ds.amkor.com
MYSQL_USER: root
MYSQL_PASSWORD: omd#d93Z#5PU
MYSQL_DATABASE: zabbix_proxy
ZBX_TIMEOUT: 7
ZBX_STARTPOLLERS: 100
ZBX_STARTPOLLERSUNREACHABLE: 50
ZBX_STARTPINGERS: 50
ZBX_STARTTRAPPERS: 10
ZBX_STARTDISCOVERERS: 15
ZBX_STARTHTTPPOLLERS: 5
ZBX_CACHESIZE: 512M
ZBX_HISTORYCACHESIZE: 256M
ZBX_HISTORYINDEXCACHESIZE: 128M
ZBX_CONFIGFREQUENCY: 1800
ZBX_PROXYMODE: 0
ZBX_JAVAGATEWAY_ENABLE: true
ZBX_JAVAGATEWAY: zabbix_java_gateway
ZBX_JAVAGATEWAYPORT: 10052
ZBX_STARTJAVAPOLLERS: 0
```

### Command
You can specify a command after deployment. It can be use also to overwrite the entry_point command.

Like this example in mysql container that set configuration.
```
command:
   - mysqld
   - --character-set-server=utf8
   - --collation-server=utf8_bin
   - --default-authentication-plugin=mysql_native_password
```

To run command inside the container use docker exec.
`$ docker exec -it "container_name" bash`

### Health Check
Same principle with command after deployment you can set a health check or command if the container is fully running.

Like for example a webserver you can check if the http port is active.

```
healthcheck:
  test: wget --no-verbose --tries=1 --spider http://localhost:80 || exit 1
  interval: 60s
  retries: 5
  start_period: 20s
  timeout: 10s
```

If we put it all together we can create compose file like this with multiple container running in a shared virtual network.

```
version: '3.8'
services:
  zabbix-mysql:
    container_name: zabbix-mysql
    image: mariadb:10.6
    networks:
      - zabbix_network
    command:
      - mysqld
      - --character-set-server=utf8
      - --collation-server=utf8_bin
      - --default-authentication-plugin=mysql_native_password
    environment:
      - MYSQL_USER=zabbix
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
    ports:
      - '3306:3306'
    volumes:
      - /var/opt/zabbix-mysql:/var/lib/mysql:rw
        #restart: always

  zabbix-server:
    container_name: zabbix-server
    image: zabbix/zabbix-server-mysql:ol-6.0-latest
    networks:
      - zabbix_network
    ports:
      - 10051:10051
    volumes:
      - /etc/localtime:/etc/localtime:ro
      #- /etc/timezone:/etc/timezone:ro 
      - /var/opt/zabbix-server/alertscripts:/usr/lib/zabbix/alertscripts:ro
      - /var/opt/zabbix-server/externalscripts:/usr/lib/zabbix/externalscripts:ro
      - /var/opt/zabbix-server/export:/var/lib/zabbix/export:rw
      - /var/opt/zabbix-server/modules:/var/lib/zabbix/modules:ro
      - /var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro
      - /var/opt/zabbix-server/ssh_keys:/var/lib/zabbix/ssh_keys:ro
      - /var/opt/zabbix-server/mibs:/var/lib/zabbix/mibs:ro
      - /var/opt/zabbix-server/snmptraps:/var/lib/zabbix/snmptraps:rw
    environment:
      - DB_SERVER_HOST=zabbix-mysql
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
      - PHP_TZ=America/Phoenix
    depends_on:
      - zabbix-mysql
        #restart: always


  zabbix-frontend:
    container_name: zabbix-frontend
    image: zabbix/zabbix-web-nginx-mysql:ol-6.0-latest
    networks:
      - zabbix_network
    ports:
      - 80:8080
      - 443:8443
    volumes:
      - /etc/localtime:/etc/localtime:ro
      #- /etc/timezone:/etc/timezone:ro
      - /var/opt/zabbix-frontend/nginx/nginx.conf:/etc/nginx/conf.d/nginx.conf:rw
      - /var/opt/zabbix-frontend/nginx:/etc/ssl/nginx:ro
      - /var/opt/zabbix-frontend/modules/:/usr/share/zabbix/modules/:ro
    environment:
      - ZBX_SERVER_HOST=zabbix-server
      - DB_SERVER_HOST=zabbix-mysql
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
      - PHP_TZ=America/Phoenix
    depends_on:
      - zabbix-mysql
      - zabbix-server
        #restart: always
  
  zabbix-agent:
    container_name: zabbix-agent
    image: zabbix/zabbix-agent2:ol-6.0-latest
    user: root
    networks:
      - zabbix_network
    privileged: true
    volumes:
      - /var/run:/var/run
    #ports:
    #  - '10050:10050'
    environment:
      - ZBX_HOSTNAME=zabbix-agent
      - ZBX_SERVER_HOST=zabbix-server
    depends_on:
      - zabbix-server
        #restart: always
  
  adminer:
    container_name: adminer
    image: adminer
      #restart: always
    ports:
      - '8000:8080'
    networks:
      - zabbix_network
        #restart: always

networks:
  zabbix_network:
    driver: bridge
```

# Registry
First you need to create a account in [dockerhub](https://hub.docker.com/).

Once registered login in terminal using this command.

`$ docker login`

This will come in handy if you will be uploading images from development team or from your own docker build to registry.

To push image to registry.

```
$ docker image tag "image-id" image_name:tag
$ docker push image_name:tag
```

# Logging and Debuggin
To check the logs of a container you can use docker or compose command.
```
$ docker log "container_name"
$ docker-compose logs
$ docker-compose logs "service_name"
``

# Housekeeping
```
$ docker volume prune
$ docker image prune
```

# Monitoring
Docker is fully monitored by Zabbix.

Template to use:
1. Docker by Zabbix Agent 2[root@gssczabbix GSSC-DOCS.wiki]# cd /home/empenc/github_old/^C
[root@gssczabbix GSSC-DOCS.wiki]# ^C
[root@gssczabbix GSSC-DOCS.wiki]# vim Docker-Podman.md 
Docker-Podman.md             GoAnywhere.md                Linux-Administration.md      Zabbix.md                    
Exim.md                      Home.md                      Nifi.md                      Zabbix-MSSQL-Integration.md  
.git/                        JBoss-Wildfly.md             Spotfire.md                  
[root@gssczabbix GSSC-DOCS.wiki]# vim Docker-Podman.md 
[root@gssczabbix GSSC-DOCS.wiki]# cat Docker-Podman.md 
**_NOTE:_**  As of this writing please use podman as RHEL and Oracle Linux has ended support for docker. 


# Installation
Add docker-ce repository, refresh repo and install using yum or dnf.

```
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
$ yum install docker-ce docker-ce-cli containerd.io 
```

Start Service 

`$ systemctl enable --now docker`

# Upgrade 
Use package manager to upgrade.

# Run - Deploy
To get started lets run a simple nginx webserver.

`$ docker run --name some-nginx -d -p 8080:80 nginx:latest`

When deploying multiple container it is advisable to use a **docker-compose** tool. 

Using docker compose you can also define the **network or namespace**. 

### Network
To create a manual virtual network use this command.

```
$ docker network create "network"
```

### Volume
You can manually mount a volume by creating a specific directory or dynamically assign it.
```
# manual mount to a directory
/var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro

#dynamic assign
volume_data:/var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro

```

### Port Forwarding
To port forward a port from container to host, here is the format.

`host:container`

```
ports:
   - '3306:3306'
```

### Image
Images can be find in public registry like dockerhub and opensuse registry.

It can be define using the registry name plus the tag/version.

`image: nginx:latest`

### Environmental Variable
Variable can be set directly to the compose file or run command but it is insecure in a production environment.

The address this you can use .env file.

```
#direct way
$ docker run --name some-nginx -d -p 8080:80 -e NGINX_HOST=foobar.com some-content-nginx

environment:
      - MYSQL_USER=zabbix
      - MYSQL_DATABASE=zabbixdb

#.env file
env_file:
      - ./.env_proxy
```

Sample .env file.

```
ZBX_HOSTNAME: muzabpprx01
ZBX_SERVER_HOST: auatiapp01.amkor.com
DB_SERVER_HOST: muzabpsql01.my.ds.amkor.com
MYSQL_USER: root
MYSQL_PASSWORD: omd#d93Z#5PU
MYSQL_DATABASE: zabbix_proxy
ZBX_TIMEOUT: 7
ZBX_STARTPOLLERS: 100
ZBX_STARTPOLLERSUNREACHABLE: 50
ZBX_STARTPINGERS: 50
ZBX_STARTTRAPPERS: 10
ZBX_STARTDISCOVERERS: 15
ZBX_STARTHTTPPOLLERS: 5
ZBX_CACHESIZE: 512M
ZBX_HISTORYCACHESIZE: 256M
ZBX_HISTORYINDEXCACHESIZE: 128M
ZBX_CONFIGFREQUENCY: 1800
ZBX_PROXYMODE: 0
ZBX_JAVAGATEWAY_ENABLE: true
ZBX_JAVAGATEWAY: zabbix_java_gateway
ZBX_JAVAGATEWAYPORT: 10052
ZBX_STARTJAVAPOLLERS: 0
```

### Command
You can specify a command after deployment. It can be use also to overwrite the entry_point command.

Like this example in mysql container that set configuration.
```
command:
   - mysqld
   - --character-set-server=utf8
   - --collation-server=utf8_bin
   - --default-authentication-plugin=mysql_native_password
```

To run command inside the container use docker exec.
`$ docker exec -it "container_name" bash`

### Health Check
Same principle with command after deployment you can set a health check or command if the container is fully running.

Like for example a webserver you can check if the http port is active.

```
healthcheck:
  test: wget --no-verbose --tries=1 --spider http://localhost:80 || exit 1
  interval: 60s
  retries: 5
  start_period: 20s
  timeout: 10s
```

If we put it all together we can create compose file like this with multiple container running in a shared virtual network.

```
version: '3.8'
services:
  zabbix-mysql:
    container_name: zabbix-mysql
    image: mariadb:10.6
    networks:
      - zabbix_network
    command:
      - mysqld
      - --character-set-server=utf8
      - --collation-server=utf8_bin
      - --default-authentication-plugin=mysql_native_password
    environment:
      - MYSQL_USER=zabbix
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
    ports:
      - '3306:3306'
    volumes:
      - /var/opt/zabbix-mysql:/var/lib/mysql:rw
        #restart: always

  zabbix-server:
    container_name: zabbix-server
    image: zabbix/zabbix-server-mysql:ol-6.0-latest
    networks:
      - zabbix_network
    ports:
      - 10051:10051
    volumes:
      - /etc/localtime:/etc/localtime:ro
      #- /etc/timezone:/etc/timezone:ro 
      - /var/opt/zabbix-server/alertscripts:/usr/lib/zabbix/alertscripts:ro
      - /var/opt/zabbix-server/externalscripts:/usr/lib/zabbix/externalscripts:ro
      - /var/opt/zabbix-server/export:/var/lib/zabbix/export:rw
      - /var/opt/zabbix-server/modules:/var/lib/zabbix/modules:ro
      - /var/opt/zabbix-server/enc:/var/lib/zabbix/enc:ro
      - /var/opt/zabbix-server/ssh_keys:/var/lib/zabbix/ssh_keys:ro
      - /var/opt/zabbix-server/mibs:/var/lib/zabbix/mibs:ro
      - /var/opt/zabbix-server/snmptraps:/var/lib/zabbix/snmptraps:rw
    environment:
      - DB_SERVER_HOST=zabbix-mysql
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
      - PHP_TZ=America/Phoenix
    depends_on:
      - zabbix-mysql
        #restart: always


  zabbix-frontend:
    container_name: zabbix-frontend
    image: zabbix/zabbix-web-nginx-mysql:ol-6.0-latest
    networks:
      - zabbix_network
    ports:
      - 80:8080
      - 443:8443
    volumes:
      - /etc/localtime:/etc/localtime:ro
      #- /etc/timezone:/etc/timezone:ro
      - /var/opt/zabbix-frontend/nginx/nginx.conf:/etc/nginx/conf.d/nginx.conf:rw
      - /var/opt/zabbix-frontend/nginx:/etc/ssl/nginx:ro
      - /var/opt/zabbix-frontend/modules/:/usr/share/zabbix/modules/:ro
    environment:
      - ZBX_SERVER_HOST=zabbix-server
      - DB_SERVER_HOST=zabbix-mysql
      - MYSQL_DATABASE=zabbixdb
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=@mk0rzabbix987!!!
      - MYSQL_ROOT_PASSWORD=@mk0rzabbix987!!!
      - PHP_TZ=America/Phoenix
    depends_on:
      - zabbix-mysql
      - zabbix-server
        #restart: always
  
  zabbix-agent:
    container_name: zabbix-agent
    image: zabbix/zabbix-agent2:ol-6.0-latest
    user: root
    networks:
      - zabbix_network
    privileged: true
    volumes:
      - /var/run:/var/run
    #ports:
    #  - '10050:10050'
    environment:
      - ZBX_HOSTNAME=zabbix-agent
      - ZBX_SERVER_HOST=zabbix-server
    depends_on:
      - zabbix-server
        #restart: always
  
  adminer:
    container_name: adminer
    image: adminer
      #restart: always
    ports:
      - '8000:8080'
    networks:
      - zabbix_network
        #restart: always

networks:
  zabbix_network:
    driver: bridge
```

# Registry
First you need to create a account in [dockerhub](https://hub.docker.com/).

Once registered login in terminal using this command.

`$ docker login`

This will come in handy if you will be uploading images from development team or from your own docker build to registry.

To push image to registry.

```
$ docker image tag "image-id" image_name:tag
$ docker push image_name:tag
```

# Logging and Debuggin
To check the logs of a container you can use docker or compose command.
```
$ docker log "container_name"
$ docker-compose logs
$ docker-compose logs "service_name"
``

# Housekeeping
```
$ docker volume prune
$ docker image prune
```

# Monitoring
Docker is fully monitored by Zabbix.

Template to use:
1. Docker by Zabbix Agent 2