## 使用说明与部署提示

> **温馨提示**
> 如果您使用的是 **阿里云 OSS / 腾讯云 COS / 本地客户端模式** 存储数据，
> **无需部署私有后端服务**，可直接使用客户端即可。

如需在 **NAS 环境** 中部署后端服务，请参考官方文档：
[NAS 部署 password-xl 教程](https://github.com/peng0105/password-xl/wiki/NAS-%E9%83%A8%E7%BD%B2-password%E2%80%90xl-%E6%95%99%E7%A8%8B)

---

## Docker 启动命令

### Linux 系统

```bash
docker run -d \
  --name password-xl-service \
  --restart unless-stopped \
  -p 8080:8080 \
  -v /password-xl-service:/password-xl-service \
  ccr.ccs.tencentyun.com/password-xl/password-xl-service:latest
```

### Windows 系统

```bash
docker run -d \
  --name password-xl-service \
  --restart unless-stopped \
  -p 8080:8080 \
  -v D:/password-xl-service:/password-xl-service \
  ccr.ccs.tencentyun.com/password-xl/password-xl-service:latest
```

> ⚠️ **重要说明**
> 请务必将 `/password-xl-service` 目录挂载到宿主机，
> 否则容器删除或重建后，**密码数据将会丢失**。

---

## 访问方式

服务启动成功后，在浏览器中访问：

```
http://127.0.0.1:8080
```

---

## 默认账号与密码说明

* 默认账号和密码存储在宿主机挂载目录中的

  ```
  /password-xl-service/password-xl.toml
  ```
* 容器首次启动时，**启动日志中也会输出默认账号信息**

> 🔐 **安全建议**
> 为保障您的账户安全，请在首次登录后 **尽快修改默认密码**
> **修改完成后需要重启容器才能生效**