# Web Client V2 

下面的配置都是以`docker`方式为例，镜像为官方s6镜像`rustdesk/rustdesk-server-s6:latest`
- 首先保证21118,21119端口已经启用
  ```
      ports:
        - 21115:21115
        - 21116:21116
        - 21116:21116/udp
        - 21117:21117
        - 21118:21118
        - 21119:21119
  ```

## HTTP 

`http`模式比较简单,下面是`docker-compose`示例
```
networks:
  rustdesk-net:
    external: false
services:
  rustdesk-server:
    container_name: rustdesk-server
    ports:
      - 21115:21115
      - 21116:21116
      - 21116:21116/udp
      - 21117:21117
      - 21118:21118
      - 21119:21119
    image: rustdesk/rustdesk-server-s6:latest
    environment:
      - RELAY=<server>:21117
      - ENCRYPTED_ONLY=1
    volumes:
      - /data/rustdesk/server:/data
    restart: unless-stopped
  rustdesk-api:
    container_name: rustdesk-api
    ports:
      - 21114:21114
    image: lejianwen/rustdesk-api
    environment:
      - TZ=Asia/Shanghai
      - RUSTDESK_API_RUSTDESK_ID_SERVER=<server>:21116
      - RUSTDESK_API_RUSTDESK_RELAY_SERVER=<server>:21117
      - RUSTDESK_API_RUSTDESK_API_SERVER=http://<server>:21114
      - RUSTDESK_API_RUSTDESK_KEY=<key>
    volumes:
      - /data/rustdesk/api:/app/data 
    networks:
      - rustdesk-net
    restart: unless-stopped
```

pc 客户端

![image](https://github.com/user-attachments/assets/fe5fb337-6511-4605-b0b1-92df1d341e43)


## HTTPS 

此种情况下一般都配置域名，下面都以`api.example.com`为例

`dokcer-compose` 配置

```
networks:
  rustdesk-net:
    external: false
services:
  rustdesk-server:
    container_name: rustdesk-server
    ports:
      - 21115:21115
      - 21116:21116
      - 21116:21116/udp
      - 21117:21117
      - 21118:21118
      - 21119:21119
    image: rustdesk/rustdesk-server-s6:latest
    environment:
      - RELAY=api.example.com
      - ENCRYPTED_ONLY=1
    volumes:
      - /data/rustdesk/server:/data
    restart: unless-stopped
  rustdesk-api:
    container_name: rustdesk-api
    ports:
      - 21114:21114
    image: lejianwen/rustdesk-api
    environment:
      - TZ=Asia/Shanghai
      - RUSTDESK_API_RUSTDESK_ID_SERVER=api.example.com:21116
      - RUSTDESK_API_RUSTDESK_RELAY_SERVER=api.example.com:21117
      - RUSTDESK_API_RUSTDESK_API_SERVER=https://api.example.com
      - RUSTDESK_API_RUSTDESK_KEY=<key>
    volumes:
      - /data/rustdesk/api:/app/data 
    networks:
      - rustdesk-net
    restart: unless-stopped
```

### 使用`443`端口

这种情况下`websocket`会使用`443`，必须配置反代，以`nginx`为例

下面这个配置来自[官方文档](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-the-web-client)
```
server {
    server_name <YOUR_DOMAIN>;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    location /ws/id {
        proxy_pass http://localhost:21118;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/relay {
        proxy_pass http://localhost:21119;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = <YOUR_DOMAIN>) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name <YOUR_DOMAIN>;
    listen 80;
    return 404; # managed by Certbot
}

```

同时PC客户端的配置中，不要填端口

![image](https://github.com/user-attachments/assets/bd548b98-c98e-49a2-9872-fbeae32a07b3)


效果图

![image](https://github.com/user-attachments/assets/77e156e2-57fe-4243-a859-c7b5e34b10f9)

![image](https://github.com/user-attachments/assets/b1b67be9-468b-4fcd-a2b5-f59b32584bfe)



### 使用非`443`端口，比如`4443`

`websocket`会使用自定义端口，一般是`21118`,`21119`，反代的配置需要改变，需要反代`21118`,`21119`的端口

此时可能遇到`21118`，`21119`的端口占用问题，因为`docker-compose`中已经暴露了`21118`,`21119`
所以修改`docker-compose`的配置，可以选择不映射端口，然后反代中指定容器的名和端口，也可以修改映射的端口

下面是例子

修改`docker-compose`

```
      - 21108:21118
      - 21109:21119
```


```
server {
    server_name <YOUR_DOMAIN>;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    listen 4443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    server_name <YOUR_DOMAIN>;
    location / {
        proxy_pass http://localhost:21108;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }


    listen 21118 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    server_name <YOUR_DOMAIN>;
    location / {
        proxy_pass http://localhost:21109;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }


    listen 21119 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}


```

PC客户端中，需要填上端口

![image](https://github.com/user-attachments/assets/7db1711b-97e4-4c35-b70e-c2e4eefd120a)

效果图

![image](https://github.com/user-attachments/assets/262de537-2cb7-4479-94d8-c58229980a17)

![image](https://github.com/user-attachments/assets/5439c4bb-7743-4cee-b9ee-88c11fde1cdc)



