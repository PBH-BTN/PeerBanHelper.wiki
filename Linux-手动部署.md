## Debian/Ubuntu/Arch Linux

使用 apt 工具安装 OpenJDK 17 或更高版本：

```shell
sudo apt-get update
sudo apt-get install openjdk-17-jdk-headless -y
```

验证安装是否成功：

```shell
java -version
```

如果安装成功，则会输出类似下列的版本号：

```plain
openjdk version "17.0.10" 2024-01-16
OpenJDK Runtime Environment (build 17.0.10+7-Debian-1deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.10+7-Debian-1deb12u1, mixed mode, sharing)
```

访问 [PBH最新版版本发布页](https://github.com/PBH-BTN/PeerBanHelper/releases/latest)，向下滚动，下载 JAR 文件。  
使用命令来启动 PBH：
```shell
java -jar -Xmx256M -XX:-ShrinkHeapInSteps -jar 替换这段文字为JAR文件的文件名
```
即可启动 PBH。如需后台/开机运行，请自行配置 systemd 系统服务。