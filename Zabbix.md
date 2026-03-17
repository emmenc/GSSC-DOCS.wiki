# Installation 

## Zabbix Server

### RPM/Repo Install
1.To get started follow this [documentation](https://www.zabbix.com/download). 

### Docker Install

Use docker-compose to install multiple container.

```
version: '3.8'
services:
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


## Zabbix Proxy
### RPM/Repo Install
1.To get started follow this [documentation](https://www.zabbix.com/download). 

### Docker Install
```
version: '3.3'
services:
    zabbix_proxy:
        container_name: zabbix_proxy
        env_file:
            - ./.env_proxy
        ports:
            - '10050:10050'
            - '10051:10051'
        volumes:
            - '/var/opt/zabbix-proxy/externalscripts:/usr/lib/zabbix/externalscripts'
            - '/var/opt/zabbix-proxy/modules:/var/lib/zabbix/modules'
        image: 'zabbix/zabbix-proxy-mysql:6.0.12-ol'
        networks:
            - zabbix
        restart: always

```

## Zabbix Java Gateway
### RPM/Repo Install
1.To get started follow this [documentation](https://www.zabbix.com/download). 

### Docker Install
```
version: '3.3'
services:
    zabbix_java_gateway:
        container_name: zabbix_java_gateway
        env_file:
          - ./.env_java_gateway
        ports:
          - '10052:10052'
        volumes:
          - '/var/opt/zabbix-java-gateway:/usr/sbin/zabbix_java/ext_lib'
        image: zabbix/zabbix-java-gateway:6.0.11-ubuntu
        networks:
          - zabbix
        restart: always
```


## Zabbix Agent
### RPM/Repo Install
1.To get started follow this [documentation](https://www.zabbix.com/download). 

### Docker Install
```
version: '3.8'
services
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
    restart: always
```


## MYSQL
### Docker Install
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
```

Sources:

Zabbix Download Site [https://www.zabbix.com/download](https://www.zabbix.com/download)  
Zabbix Repository [https://repo.zabbix.com/zabbix/6.0/](https://repo.zabbix.com/zabbix/6.0/)
