### docker-compose

```yaml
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
       - RELAY=<server[:21117]>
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
       - RUSTDESK_API_RUSTDESK_ID_SERVER=<server[:21116]> #21116
       - RUSTDESK_API_RUSTDESK_RELAY_SERVER=<server[:21117]> #21117
       - RUSTDESK_API_RUSTDESK_API_SERVER=http://<server[:21114]> #21114
       #- RUSTDESK_API_RUSTDESK_KEY=<key>
     volumes:
       - /data/rustdesk/api:/app/data #将数据库挂载
       - /data/rustdesk/server:/app/conf/data #挂载key文件到api容器，可以不用使用 RUSTDESK_API_RUSTDESK_KEY
     networks:
       - rustdesk-net
     restart: unless-stopped
     depends_on:
       - rustdesk-server
```

### 如果使用`自定义KEY`，会需要修改启动脚本，覆盖镜像中的`/etc/s6-overlay/s6-rc.d/hbbr/run`和
`/etc/s6-overlay/s6-rc.d/hbbr/run`

1. 创建`hbbr/run`
    ```sh
    #!/command/with-contenv sh
    cd /data
    PARAMS=
    [ "${ENCRYPTED_ONLY}" = "1" ] && PARAMS="-k ${KEY}"
    /usr/bin/hbbr $PARAMS
    ```
2. 创建`hbbs/run`
    ```sh
    #!/command/with-contenv sh
    sleep 2
    cd /data
    PARAMS=
    [ "${ENCRYPTED_ONLY}" = "1" ] && PARAMS="-k ${KEY}"
    /usr/bin/hbbs -r $RELAY $PARAMS
    ```
3. 修改`docker-compose.yml`中的`s6`部分
     ```yaml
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
           - RELAY=<server[:21117]>
           - ENCRYPTED_ONLY=1
           - KEY=<key>  #自定义KEY
         volumes:
           - /data/rustdesk/server:/data
           - /data/rustdesk/server/hbbr/run:/etc/s6-overlay/s6-rc.d/hbbr/run
           - /data/rustdesk/server/hbbs/run:/etc/s6-overlay/s6-rc.d/hbbs/run
         restart: unless-stopped
       rustdesk-api:
         container_name: rustdesk-api
         ports:
           - 21114:21114
         image: lejianwen/rustdesk-api
         environment:
           - TZ=Asia/Shanghai
           - RUSTDESK_API_RUSTDESK_ID_SERVER=<server[:21116]> #21116
           - RUSTDESK_API_RUSTDESK_RELAY_SERVER=<server[:21117]> #21117
           - RUSTDESK_API_RUSTDESK_API_SERVER=http://<server[:21114]> #21114
           - RUSTDESK_API_RUSTDESK_KEY=<key>
         volumes:
           - /data/rustdesk/api:/app/data
         networks:
           - rustdesk-net
         restart: unless-stopped
     ```