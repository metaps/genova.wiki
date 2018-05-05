## Encrypt of environment variable

First you need to create master key with [KMS](https://aws.amazon.com/kms/).

```bash
$ docker exec -it genova-rails /bin/bash
$ bundle exec ecs_deployer encrypt --master-key={master-key} --value='{value}'
Encrypted value: ${...}
```

## Decrypt of environment variable

```bash
$ docker exec -it genova-rails /bin/bash
$ bundle exec ecs_deployer decrypt --value='${value}'
Decrypted value: ...
```