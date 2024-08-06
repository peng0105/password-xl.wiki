> 温馨提示：使用官网前端页面服务，是不需要部署前端项目的

### 成功安装Docker后执行已下命令即可启动
```
docker run --name password-xl-web -d --restart unless-stopped -p 80:80 huangypeng/password-xl-web
```
> -p 的第一个端口号可以根据需要替换

### 访问地址
http://127.0.0.1:80