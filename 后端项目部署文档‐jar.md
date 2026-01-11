> **温馨提示**
> 如果您使用的是 **阿里云 OSS / 腾讯云 COS / 本地客户端模式** 存储数据，
> **无需部署私有后端服务**，可直接使用客户端即可。

---

## 一、准备运行环境

### 1️⃣ 安装 JDK 25

请先在服务器或本地机器上 **自行下载安装 JDK 25**，并确保已正确配置环境变量：

```bash
java -version
```

确认输出为 **Java 25** 版本即可。

---

## 二、下载程序包

### 2️⃣ 下载 `password-xl-service.jar`

请前往 **项目开源仓库**，下载最新版本的：

```
password-xl-service-*.jar
```

建议放置在一个单独的目录中运行（如 `/opt/password-xl/` 或 `D:/password-xl/`）。

---

## 三、启动程序

### Linux（后台运行）

```bash
nohup java -jar password-xl-service-1.0.0.jar \
  --work-path=/password-xl-service \
  > password-xl.log 2>&1 &
```

> 可通过 `tail -f password-xl.log` 查看启动日志

---

### Windows（后台运行）

```bat
javaw -jar password-xl-service-1.0.0.jar ^
  --work-path=D:/password-xl-service ^
  --data=D:/password-xl-service
```

> `javaw` 启动后不会弹出控制台窗口，适合后台运行

---

## 四、参数说明

### `--work-path`

用于指定 **数据存储目录与配置文件目录**，包括：

* 用户密码数据
* 系统配置文件（`password-xl.toml`）
* 运行所需的本地文件

> ⚠️ **注意事项**
>
> * 若 **不指定 `--work-path`**
>
>   * 密码数据将默认存储在：
>
>     ```
>     /password-xl-service
>     ```
>   * 配置文件也会自动在该目录下生成
> * 请确保该目录具备 **读写权限**
> * 建议使用 **独立且可长期保留的目录**，避免误删导致数据丢失

---

## 五、启动后说明

* 服务启动成功后，默认监听端口：`8080`
* 默认账号和密码：

  * 存储在 `work-path` 指定目录下的 `password-xl.toml` 文件中
  * 同时也会在 **首次启动日志** 中输出

> 🔐 **安全建议**
> 首次登录后请 **尽快修改默认密码**
> 修改完成后需 **重启服务** 才能生效