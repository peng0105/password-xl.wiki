> 如果您计划使用 **官网提供的前端页面服务，无需自行部署前端项目**

> 如果您计划使用 **私有后端服务，也无需自行部署前端项目**，最新后端部署包已包含前端页面服务

---

## 一、创建部署目录

建议统一使用 `/password-xl` 作为前端部署根目录：

```bash
mkdir -p /password-xl && cd /password-xl
```

---

## 二、下载并安装 Nginx

### 1️⃣ 下载 Nginx 源码包

```bash
wget https://nginx.org/download/nginx-1.27.0.tar.gz
```

---

### 2️⃣ 解压 Nginx

```bash
tar -zxvf nginx-1.27.0.tar.gz
```

---

### 3️⃣ 进入 Nginx 源码目录

```bash
cd nginx-1.27.0
```

---

### 4️⃣ 编译并安装 Nginx

```bash
./configure --prefix=/password-xl/nginx && make && sudo make install
```

> 若系统未安装编译依赖（如 `gcc`、`make`），请先安装对应依赖后再执行

---

### 5️⃣ 进入 Nginx 安装目录

```bash
cd ../nginx
```

---

## 三、配置 Nginx

### 1️⃣ 编辑配置文件

> 不熟悉 `vim` 的用户，也可以使用其他文本编辑工具进行修改

```bash
vim ./conf/nginx.conf
```

---

### 2️⃣ `nginx.conf` 完整示例配置

```nginx
#user  nobody;
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout  65;
    gzip  on;

    access_log  logs/access.log;

    server {
        listen       80;
        server_name  localhost;

        location / {
            root   /password-xl/dist;
            index  index.html index.htm;
            try_files $uri $uri/ /index.html;
        }
    }
}
```

> 📌 **说明**
>
> * 以上配置为 **HTTP 模式部署**
> * `root /password-xl/dist` 为前端静态文件目录
> * `try_files` 用于支持前端路由（SPA）

> 🔒 **HTTPS 说明**
> HTTPS 配置相对复杂，如有需要可联系作者协助配置

---

## 四、部署前端文件

### 1️⃣ 下载前端部署包

请从官方渠道下载 `password-XL` 前端部署压缩包（password-xl-web-dist-x.x.x.zip），并放置在：

```
/password-xl/
```

---

### 2️⃣ 解压前端文件

```bash
cd /password-xl
tar -zxvf password-XL.tar.gz
```

解压完成后，目录结构应类似：

```
/password-xl
├── dist
│   ├── index.html
│   ├── assets/
│   ├── favicon.ico
│   └── index.html
└── nginx
```

---

## 五、启动 Nginx

```bash
./nginx/sbin/nginx
```

如需重载配置：

```bash
./nginx/sbin/nginx -s reload
```

---

## 六、访问方式

在浏览器中访问：

```
http://服务器IP
```

如部署在本机：

```
http://127.0.0.1
```

> 如果您是云服务器或开启了防火墙，请注意放行80端口

---

## 七、部署完成 🎉

至此前端项目部署完成，感谢您的使用！
如在部署或使用过程中遇到任何问题，欢迎留言或联系作者反馈。