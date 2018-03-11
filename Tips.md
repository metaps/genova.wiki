## 環境変数の暗号化

事前にKMSでマスターキーを登録しておく必要がある。

```bash
$ docker exec -it genova-rails /bin/bash
$ bundle exec ecs_deployer encrypt --master-key={master-key} --value='test'
Encrypted value: ${...}
```

## 環境変数の復号化

```bash
$ docker exec -it genova-rails /bin/bash
$ bundle exec ecs_deployer decrypt --value='${...}'
Decrypted value: ...
```