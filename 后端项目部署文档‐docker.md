> 温馨提示：若您使用阿里云OSS、腾讯云COS、本地客户端存储数据，无需部署私有后端服务

### 准备配置文件(/password-xl-service/password-xl.toml)

linux：

```
mkdir /password-xl-service && vim /password-xl-service/password-xl.toml
```

windows：

```
在D盘下新建 `password-xl-service` 目录，在目录中新建 password-xl.toml 文件
```

文件内容：

```
[[user]]
username = "user1"
password = "123456"

[[user]]
username = "user2"
password = "123789"
```

### 执行以下命令即可启动后端服务
linux：

```
docker run --name password-xl-service -d --restart unless-stopped -p 8080:8080 -v /password-xl-service/:/password-xl-service/ huangypeng/password-xl-service
```

windows：

```
docker run --name password-xl-service -d --restart unless-stopped -p 8080:8080 -v D:/password-xl-service/:/password-xl-service/ huangypeng/password-xl-service
```

### 后端服务地址
http://127.0.0.1:8080