直接修改 config.yml:

```yaml
# Http 服务器设置
server:
  http: 9898
  address: 127.0.0.1
  prefix: http://127.0.0.1:9898
  token: "*************************" # <-- 你的管理 Token
```