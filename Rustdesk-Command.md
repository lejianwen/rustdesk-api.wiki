
## 来源

在查看rustdesk server端的代码时发现有个`check_cmd`但必须满足`addr.ip().is_loopback()`（本地回环地址）才会执行

官方现已支持的指令有：

1. ID server

   - `relay-servers(rs) <separated by ,>` 设置|查看中继服务器
   - `reload-geo(rg)` 重新加载地理位置数据库,**但没有实际执行代码**
   - `ip-blocker(ib) [<ip>|<number>] [-]` 设置|查看IP频率限制,这个具体的作用在`check_ip_blocker`中,只对`RegisterPk`进行了限制
   - `ip-changes(ic) [<id>|<number>] [-]` 似乎不会影响任何功能
   - `always-use-relay(aur)` 设置|查看是否总是使用中继服务器
   - `test-geo(tg) <ip1> <ip2>` 测试地理位置

2. Relay Server

   - "blacklist-add(ba) <ip>",
   - "blacklist-remove(br) <ip>",
   - "blacklist(b) <ip>",
   - "blocklist-add(Ba) <ip>",
   - "blocklist-remove(Br) <ip>",
   - "blocklist(B) <ip>",
   - "downgrade-threshold(dt) [value]",
   - "downgrade-start-check(t) [value(second)]",
   - "limit-speed(ls) [value(Mb/s)]",
   - "total-bandwidth(tb) [value(Mb/s)]",
   - "single-bandwidth(sb) [value(Mb/s)]",
   - "usage(u)"

## 要求

`hbbs`,`hbbr`,`api`必须都在同一个环境中，就是使用的是同一个本地回环地址`::1`,`127.0.0.1`

所以我将官方`s6`和`api`容器进行了整合，在`lejianwen/rustdesk-api:full-s6`中

容器`Dockerfile`是`Dockerfile_full_s6`



## 作用

- 官方指令的支持，更方便的管理`server`和`relay server`
- 方便其他fork版本的`server`可以添加自定义的指令和改变判定方式，然后在`api`后台添加自定义指令进行整合

## 我的server

- https://github.com/lejianwen/rustdesk-server
- s6镜像 [lejianwen/rustdesk-server-s6:latest](https://hub.docker.com/r/lejianwen/rustdesk-server-s6)


在`lejianwen/rustdesk-api:full-s6`的基础上增加了`MUST_LOGIN`判断是否必须登录才能链接。如果想通过jwt验证token合法性,需要设置`RUSTDESK_API_JWT_KEY`



