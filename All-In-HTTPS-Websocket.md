# 全部配置走HTTPS+Websocket

1. docker-compose配置
    - 上面的`<server>`是你的域名，根据实际情况修改
    - 如果nginx不是用docker方式，根据情况修改映射的端口并修改反向代理配置
      docker-compose.yml
      ```yaml
       networks:
         rustdesk-net:
           external: false
       services:
         rustdesk:
           image: lejianwen/rustdesk-server-s6:latest
           environment:
             - RELAY=<server>
             - ENCRYPTED_ONLY=1
             - MUST_LOGIN=Y #是否必须登录
             - TZ=Asia/Shanghai
             - RUSTDESK_API_RUSTDESK_ID_SERVER=<server> #21116
             - RUSTDESK_API_RUSTDESK_RELAY_SERVER=<server> #21117
             - RUSTDESK_API_RUSTDESK_API_SERVER=https://<server> #21114
             - RUSTDESK_API_JWT_KEY=xxxxxx # jwt key
           volumes:
             - /data/rustdesk/server:/data  #将server的key挂载出来
             - /data/rustdesk/api:/app/data #将数据库挂载
           networks:
             - rustdesk-net
           restart: unless-stopped
      ```

2. nginx反向代理配置
   - 这里的`<server>`是你的域名或者ip，根据实际情况修改，`rustdesk`是`docker-compose`中的服务名，如果非docker方式，根据情况修改
   ```
   server {
       server_name <server>;
       listen 443 ssl;
       ssl_certificate /etc/nginx/ssl/<server>/fullchain.pem; 
       ssl_certificate_key /etc/nginx/ssl/<server>/privkey.pem; 
       location / {
           proxy_set_header        X-Real-IP       $remote_addr;
           proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_pass http://rustdesk:21114/;
       }
   
       location /ws/id {
           proxy_pass http://rustdesk:21118;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "Upgrade";
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   
       location /ws/relay {
           proxy_pass http://rustdesk:21119;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "Upgrade";
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }

   }
   
   server {
       if ($host = <server>) {
           return 301 https://$host$request_uri;
       }
   
       server_name <server>;
       listen 80;
       return 404; 
   }
   ```