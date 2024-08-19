我们鼓励开发者为 PeerBanHelper 编写或改进 WebUI。

## 启用外部 WebUI

PeerBanHelper 允许从文件系统加载 WebUI 文件，这对于第三方 WebUI 十分重要。  
要替换内置 WebUI，则必须在 `config.yml` 中手动添加一个隐藏设置：

```yaml
server:
  ...
  external-webui: true
```

然后将 WebUI 文件放置到 `data/static` （需要手动新建目录）

## 禁用 CORS

使用非 PeerBanHelper 提供的 HTTP Server 时您可能会遇到跨域问题，如果遇到此类情况，请放行 CORS：

```yaml
server:
...
  # 允许 CORS 跨站，仅在使用外部 PBH WebUI 时才应该启用
  # Allow CORS, should be enabled when you use external WebUI only.
  allow-cors: false
```

## 查看 WebAPI 文档

自 v6.0.1 开始，您可以在这里查看完整的 API 文档：

https://peerbanhelper.apifox.cn

通过名称旁边的折叠菜单可以切换版本号。

![image](https://github.com/user-attachments/assets/039dc227-d707-4e15-9d97-1f9fb3743d6c)
