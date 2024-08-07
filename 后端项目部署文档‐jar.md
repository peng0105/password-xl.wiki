> 温馨提示：若您使用阿里云OSS、腾讯云COS、本地客户端存储数据，无需部署私有后端服务

### 自行下载并安装 JDK21

### 在开源仓库中下载最新 password-xl-service.jar 包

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

### 启动程序

linux 后台运行：
```
nohup java -jar .\password-xl-service-1.0.0.jar --work-path=/password-xl-service 2>&1 &
```

windows 后台运行：
```
javaw -jar .\password-xl-service-1.0.0.jar --work-path=D:/password-xl-service --data=D:/password-xl-service
```

> --work-path 指定数据存储与配置文件目录，若不指定工作目录密码数据会默认存储在/password-xl-service目录，配置文件会自动在./password-xl.toml、/data/password-xl.toml、/password-xl.toml、/password-xl-service/password-xl.toml 路径中寻找