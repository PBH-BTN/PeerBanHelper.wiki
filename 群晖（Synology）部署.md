## 创建数据目录

首先，为 PBH 创建文件夹，用于存放 PBH 的配置文件。

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/8ee3a716-f192-4392-8362-c7c6a1f6e11f)

在 Container Manager 中，选择项目，点击新增按钮，来源选择 “创建 docker-compose.yml”（请务必先选择来源，否则后续操作将覆盖已设置的内容）。

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/ba742cc3-583e-4798-8947-f72ccc892164)

随后，点击 `设置路径` 按钮，配置 Docker Compose 的位置到我们刚刚创建的好的文件夹：

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/fa0efd6c-182c-43ea-99b1-5116ba55fbc1)

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/642f8d48-69e5-4fa3-b5d6-92750100996d)

## 获取版本标签

首先访问 [PBH最新版版本发布页](https://github.com/PBH-BTN/PeerBanHelper/releases/latest)，向下滚动，找到如图所示的 “Docker 用户” 章节，并复制镜像标签备用。  

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/06c4d9be-31a8-4873-9e1a-adf44e4f81e8)

**不要拉取 latest 镜像，你可能会得到一个远古/开发版本，出问题将无法获得支持。**  
**请不要直接拉取 3.2 版本，这只是个例子！**

```yaml
version: "3.9"
services:
  peerbanhelper:
    image: "ghostchu/peerbanhelper:<最新版本号>"
    restart: unless-stopped
    container_name: "peerbanhelper"
    volumes:
      - ./:/app/data
    ports:
      - "9898:9898"
    environment:
      - PUID=0
      - PGID=0
      - TZ=UTC
```

然后粘贴到编辑框中（图中仅为示例参考）

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/bafd7b87-8c0e-4c65-81f0-b8ce378f5071)

如果询问你是否设置网页门户，请**不要启用**：

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/849ed06a-ddc9-4ac5-bb89-a6062b5fe36d)

一路下一步，启动容器。首次启动完成后，配置文件应该会自动生成，配置好配置文件后再次重启 Docker 容器即可使用。

![image](https://github.com/Ghost-chu/PeerBanHelper/assets/30802565/758356d6-6cd0-42c4-a011-fbf5a66ebebd)

## 如果无法连接 QB/TR

### 原因1：使用了 127.0.0.1

参见 [常见问题-PeerBanHelper 运行在 Docker 里时，下载器 IP 地址怎么填，127.0.0.1 不管用](https://github.com/PBH-BTN/PeerBanHelper#peerbanhelper-%E8%BF%90%E8%A1%8C%E5%9C%A8-docker-%E9%87%8C%E6%97%B6%E4%B8%8B%E8%BD%BD%E5%99%A8-ip-%E5%9C%B0%E5%9D%80%E6%80%8E%E4%B9%88%E5%A1%AB127001-%E4%B8%8D%E7%AE%A1%E7%94%A8) 进行解决

### 原因2：PBH 容器未自动加入 Bridge 网络组

此情况仅在少部分设备上出现，部分设备可能需要手动加入 bridge 网络组：

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/e0c6e5b0-13d0-4f65-94d0-823146a0a111)
