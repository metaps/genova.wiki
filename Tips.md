## Encrypt of environment variable

First you need to create master key with [KMS](https://aws.amazon.com/kms/).

```bash
$ docker-compose run --rm rails ecs_deployer encrypt --master-key=[MASTER-KEY] --value='[VALUE]'
Encrypted value: ${...}
```

## Decrypt of environment variable

```bash
$ docker-compose run --rm rails ecs_deployer decrypt --value='${[VALUE]}'
Decrypted value: ...
```