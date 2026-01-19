近期发现有不少小伙伴在 NAS 上部署 **password-xl** 项目，为了让大家少踩坑、快速上手，我整理了这份部署说明文档，按照步骤操作即可完成部署 ✅

> **部署过程如遇到问题**
>
> * 可加我微信：**huangyanpeng1864**
> * 或直接在项目仓库中提 Issue

---

### 一、部署环境说明

* **NAS 设备**：极空间 Z4 Pro

  > 其他品牌 NAS（群晖、威联通等）操作思路基本一致
* **部署方式**：前后端整合镜像

  > 只需要部署 **一个容器**，无需额外配置前端或数据库
* **资源要求**：内存占用大概 **50MB** 左右

---

## 1️⃣ 打开极空间 Docker

在极空间系统中进入 **Docker** 页面。

<img width="2159" height="800" alt="image" src="https://github.com/user-attachments/assets/4e5e8341-6939-4072-bd82-45beaa401379" />

---

## 2️⃣ 填写项目信息

### 项目名称

```
password-xl
```

### 项目内容（docker-compose）

请完整复制以下内容：

```yaml
services:
  password-xl-service:
    image: ccr.ccs.tencentyun.com/password-xl/password-xl-service:latest
    container_name: password-xl-service
    restart: unless-stopped
    ports:
      - "9080:8080"
    volumes:
      - NAS目录:/password-xl-service
```
> 启动后如果报CPU指令不支持的问题可以把镜像换成：ccr.ccs.tencentyun.com/password-xl/password-xl-service-jvm:latest
### 📌 关于 NAS 目录说明（非常重要）

* 使用 **路径查询功能**，选择一个 **空目录** 即可
* 该目录用于保存 **密码数据和配置文件**
* 注意不要漏掉：横线 `-`、空格、英文冒号 `:`

示例截图如下：

<img width="1571" height="754" alt="image" src="https://github.com/user-attachments/assets/4be64eb0-009c-4688-b904-8e82f3a12ff4" />

<img width="1230" height="701" alt="image" src="https://github.com/user-attachments/assets/4e7340d2-1206-428c-9477-f108d3530f38" />


---

## 3️⃣ 创建项目并启动容器

点击 **创建项目**，稍等片刻即可看到容器启动成功。

<img width="1563" height="748" alt="image" src="https://github.com/user-attachments/assets/d1dd40a3-d32d-4ab3-8250-4902fd3578b4" />


---

### 🔐 初始登录密码说明

**首次部署 password-xl 时：**

* 系统会自动生成一个 **随机登录密码**
* 该密码会输出在 **容器日志** 中

<img width="1659" height="760" alt="image" src="https://github.com/user-attachments/assets/0dbd044f-e2a4-406d-a86a-26261068e47d" />


同时，这个密码会被保存到你刚才选择的 NAS 目录的`password-xl.toml`文件中。

建议将密码修改为自己容易记住但足够安全的密码，**修改后需要重启容器才会生效**。

<img width="1581" height="778" alt="image" src="https://github.com/user-attachments/assets/99f3247e-9bcd-4d2f-895b-21fa09675c96" />

---

## 4️⃣ 访问 password-xl

在局域网浏览器中输入：

```
http://NAS_IP:端口
```

例如：

* NAS IP：`192.168.31.3`
* 映射端口：`9080`

访问地址即为：

```
http://192.168.31.3:9080/
```

<img width="2559" height="900" alt="image" src="https://github.com/user-attachments/assets/bda2460f-7bb3-454e-896a-7f2ef39c9c30" />


---

## 5️⃣ 密码存储方式选择说明

password-xl 支持多种密码存储方式：

* ☁️ 阿里云
* ☁️ 腾讯云
* 🏠 项目自带的 **私有存储**

> 如果你比较 **爱折腾**，也可以选择把密码数据放到云存储中，多一层保障。
> 并不是说私有存储不安全，只是万一哪天 NAS 被折腾坏了，密码也一起没了，又要掉好多头发了。

---

## 6️⃣ 使用私有存储登录

在登录页面中：

* 选择 **私有存储**
* 使用容器日志中生成的初始密码或你后来手动修改过的密码

<img width="2559" height="800" alt="image" src="https://github.com/user-attachments/assets/df576684-a369-46e4-9233-0db77f1062d4" />

---

## 7️⃣ 首次使用说明

第一次进入系统后，需要设置 **主密码**：

* 支持：
  * 标准密码
  * 图案密码
* ⚠️ **该主密码无法找回**，一旦忘记，之前保存的密码将 **无法解密恢复**

❗请务必妥善保管主密码 

---

### ✅ 到这里，你的 password-xl 已成功部署完成

如果使用过程中遇到问题，或有好的建议，欢迎加我微信（huangyanpeng1864），或在开源地址提交 **Issue**
