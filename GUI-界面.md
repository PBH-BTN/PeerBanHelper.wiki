GUI 界面是 v3.3.0 引入的新功能，在支持桌面环境上，PeerBanHelper 将会创建一个 GUI 以供用户操作。

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/bb72b9d0-4a86-49ca-b43a-ba9a591d4838)

## 最小化到通知区域

在支持托盘菜单的系统上，点击窗口关闭按钮，PeerBanHelper 会自动最小化到通知区域。如果要退出 PeerBanHelper，请在图标上面右键，并点击 “Exit”。

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/add9de45-0590-4ae7-aa51-c0589622f8b2)

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/af88c598-148d-4683-b4dd-3a94766ce535)

## 禁用 GUI

在部分 Linux 发行版上，GUI 可能工作不正常（或导致程序卡死）。如果遇到这种情况，则需要禁用 GUI 界面。操作方式很简单，在命令最后添加 nogui 参数即可。

```shell
java .... -jar PeerBanHelper.jar nogui
```

如果您是 Windows 操作系统，请使用懒人包内的`以控制台模式启动.bat`。 

![image](https://github.com/PBH-BTN/PeerBanHelper/assets/30802565/3c9c97ad-b778-4db7-a788-ea3cfe8e699b)
