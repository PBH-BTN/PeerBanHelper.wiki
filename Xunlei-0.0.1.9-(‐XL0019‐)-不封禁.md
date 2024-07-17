~~由于 XL0019 默认会给其它 BT 用户上传，因此 PBH 默认不封禁 0.0.1.9，但如果您确有需要，您可以通过更改配置文件来封禁它。~~

自 5.0.1 开始，PBH 将重新封禁所有 XL0019 客户端：[[社区通报] 重新封禁 -XL0019- (Xunlei 0.0.1.9) 客户端](https://github.com/PBH-BTN/PeerBanHelper/issues/254)

## 第一步，将例外规则从规则列表中删除

打开 `data/profile.yml`，删除如图所示的行：

```diff
   peer-id-blacklist:
     enabled: true
     ban-duration: default
     banned-peer-id:
-      - '{"method":"STARTS_WITH","content":"-xl0019", hit: "FALSE"}' # 排除新版迅雷（会提供上传）
       - '{"method":"STARTS_WITH","content":"-xl"}'
```

```diff
   # 客户端名称封禁
   client-name-blacklist:
     enabled: true
     # 封禁时间，单位：毫秒，使用 default 则跟随全局设置
     ban-duration: default
     banned-client-name:
-      - '{"method":"CONTAINS","content":"xunlei 0019", "hit": "FALSE"}' # 排除新版迅雷（会提供上传）
-      - '{"method":"CONTAINS","content":"xunlei 0.0.1.9", "hit": "FALSE"}' # 排除新版迅雷（会提供上传）
       - '{"method":"CONTAINS","content":"xunlei"}'
```

## 第二步，删除用户脚本文件

在 `data/scripts` 中，找到 `thunder-check.av` 并删除。