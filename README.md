# 部署 coder-server

- coder-server   提供VScode的代码编写和权限控制。


## 1.coder-server

```sh
$ git clone https://gitee.com/hujianli94net/code-server.git

$ cd code-server
$ mkdir /data/coder -p
$ chown -R 1000:1000 /data/coder
$ chmod -R 700 /data/coder
```


制作镜像
```sh
# coder-server
$ cd code-server/dockerfile/code-server
$ docker build -t coder-server:v4.13.0 .
```



## 2.nginx反向代理配置


```conf
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

upstream code {
    server code:8080;
    keepalive 32;
}

server {
    listen 80;
    server_name code.autom.studio;
    access_log /var/log/nginx/code_302_access.log main;
    error_log /var/log/nginx/code_302_error.log;
    return 302 https://$server_name$request_uri;
}

server {
    include ssl.d/autom_ssl.conf;
    server_name code.autom.studio;
    access_log /var/log/nginx/code_access.log main;
    error_log /var/log/nginx/code_error.log;

    if ($http_user_agent ~ "MSIE" ) {
        return 303 https://browser-update.org/update.html;
    }

    location / {
        proxy_pass http://code;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Accept-Encoding gzip;
        proxy_set_header X-Frame-Options SAMEORIGIN;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```


## 3.vscode插件下载

插件下载地址：

- https://marketplace.visualstudio.com/vscode


离线下载地址：
- https://vsc-extension.dreamsoul.cn/
