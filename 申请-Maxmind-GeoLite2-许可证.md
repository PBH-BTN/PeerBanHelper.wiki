PeerBanHelper 在安装 GeoLite2 数据库后，将能够显示 Peers 的 IP 地址归属地，ASN 和 AS 组织信息。便于您快速查看 IP 地址的信息。  
同时，您也能够根据 IP 地理信息和 ASN 号对 Peers 进行封禁。

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/2a9873a2-a050-48ba-a394-091484cfc08c)

## 注册 Maxmind 账号

由于 Maxmind 的用户协议要求，我们不能在 PBH 中自带 GeoLite2 数据库文件，因此您必须手动注册和下载。  
打开 [GeoLite2 产品许可申请页面](https://www.maxmind.com/en/geolite2/signup?utm_source=kb&utm_medium=kb-link&utm_campaign=kb-create-account) ，填写表单申请。  
当账号创建完成后，前往[登陆页面](https://www.maxmind.com/en/account/login) 登录账号。

## 生成许可证

在确认您拥有产品许可后，就需要生成许可证了。点击左侧导航栏的 “Manage License Keys”，进入许可证管理页面。
![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/83f79185-5735-4af3-bef0-9953fd32ddc0)  
点击 “Generate new license key” 生成新的许可证密钥。
![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/09517c2a-521c-40cc-943c-1ab32f9d7568)  
![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/8fedfb26-0d17-435a-a480-653d575e142e)  
复制 Account ID 和 License Key 备用。

## 安装许可证

打开 PeerBanHelper 的 config.yml，找到如图所示的部分，将 Account ID 和 License Key 复制进去。

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/49c3f493-9ea6-437b-8872-b0b260178399)

## 下载和更新 MMDB 数据库

下载和更新数据库的工作由 PeerBanHelper 自动完成，确保配置无误且后，重新启动 PeerBanHelper，则可以看到 PBH 开始自动更新数据库。如果更新失败，请尝试给 PeerBanHelper 挂个代理。

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/14f8d025-f3ae-46d1-b9d5-1b3335ea488a)








