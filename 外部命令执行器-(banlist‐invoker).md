PeerBanHelper 除了可以调用 WebAPI 从下载器上屏蔽 Peers 以外，也可以执行外部系统命令。  
外部命令执行器只能简单的执行命令，如果您还需要对数据进行处理再执行（甚至是网络请求等），请使用 [AviatorScript脚本引擎](https://github.com/PBH-BTN/PeerBanHelper/wiki/AviatorScript-%E8%84%9A%E6%9C%AC%E5%BC%95%E6%93%8E)  

外部命令执行器能够在发生以下事件的时候，执行外部系统命令：

* Peers 封禁
* Peers 解封禁
* 重置封禁列表状态

执行命令时，除了会替换命令中的占位符外，也会设置环境变量。您可以选择自己喜欢的方式获取数据信息。  
默认配置下，启用外部命令执行器后，将调用安装的 ipset 与 iptables 配合从系统层面封禁 Peers。

> [!NOTE]
> 不建议在自己日常使用的设备上使用外部命令执行器操作 ipset 或系统防火墙。这是因为恶意吸血者有时会使用 CloudFlare Warp VPN服务代理它们的流量。然而，这会导致 PeerBanHelper 封禁 CloudFlare 的 IP 地址，从而引发部分网站无法访问的问题。  


```yaml
# 封禁列表处理
# PBH 能够除了调用 BT 客户端的封禁 API 外，还能够进行如下操作，以便适配更多其它客户端
banlist-invoker:
  # 生成 ipfilter.dat 文件
  ipfilter-dat:
    enabled: false
  # 执行指定的系统命令
  # 所有的可用占位符都会被注册到执行的命令的进程环境变量中
  #如果您的命令没有读取环境变量的能力，则也可以使用 {%占位符名%}，这样 PBH 会在执行前替换命令中的占位符，但请注意转义问题
  # 可用占位符列表：
  #peer.ip - 对等体 IP 地址
  #peer.port - 对等体端口
  #meta.context - 封禁模块上下文
  #meta.description - 封禁描述
  #meta.banAt - 封禁时间
  #meta.unbanAt - 解封时间
  #meta.peer.id - PeerID
  #meta.peer.clientName - UserAgent 客户端名称字符串
  #meta.peer.uploaded - 总上传量
  #meta.peer.downloaded - 总下载量
  #meta.peer.progress - 客户端进度
  #meta.torrent.id - Torrent ID
  #meta.torrent.name - Torrent 名称
  #meta.torrent.hash - Torrent 的 Info Hash
  #meta.torrent.size - Torrent 大小
  command-exec:
    enabled: false
    reset:
      - "/bin/sh -c 'ipset destroy peerbanhelper-blocklist'"
      - "/bin/sh -c 'ipset create peerbanhelper-blocklist hash:ip'"
      - "/bin/sh -c 'iptables -I INPUT -m set --match-set peerbanhelper-blocklist src -j DROP'"
      - "/bin/sh -c 'iptables -A OUTPUT -m set --match-set peerbanhelper-blocklist dst -j DROP'"
    ban:
      - "/bin/sh -c 'ipset add peerbanhelper-blocklist ${peer.ip}'"
    unban:
      - "/bin/sh -c 'ipset remove peerbanhelper-blocklist ${peer.ip}'"
```