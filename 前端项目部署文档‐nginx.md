> 温馨提示：使用官网前端页面服务，是不需要部署前端项目的

### 创建部署目录


```
mkdir /password-xl && cd /password-xl
```


### 下载nginx

```
wget https://nginx.org/download/nginx-1.27.0.tar.gz
```

### 解压nginx

```
tar -zxvf nginx-1.27.0.tar.gz
```

### 进入nginx目录

```
cd nginx-1.27.0
```

### 安装nginx

```
./configure --prefix=/password-xl/nginx && make && sudo make install
```


### 进入安装目录

```
cd ../nginx
```


### 修改nginx配置文件（不会使用vim的可以用其他工具修改）


```
vim ./conf/nginx.conf
```
##### nginx.conf 文件完整内容：

```
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;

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
		listen 80;
		server_name localhost;
		
		location / {
			root /password-xl/dist/;
			index  index.html index.htm;
			try_files  $uri $uri/ /index.html;
		}
	}
}

```
> 以上为http服务部署，https版本部署比较复杂，如有需要可联系作者


### 下载password-XL前端部署文件并放置在 **/password-xl/** 目录下


### 进入password-XL目录并解压前端部署文件

```
cd /password-xl && tar -zxvf password-XL.tar.gz ./
```

### 启动nginx

```
./nginx/sbin/nginx
```

### 至此前端项目部署完成，感谢您的使用，如有任何问题欢迎留言或联系作者