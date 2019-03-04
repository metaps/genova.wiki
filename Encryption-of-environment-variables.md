Environment variables can be encrypted and defined in tasks.

## Encrypt

First you need to create master key with [KMS](https://aws.amazon.com/kms/).

```bash
$ docker-compose run --rm rails ecs_deployer encrypt --master-key=[MASTER-KEY] --value='[VALUE]'
Encrypted value: ${...}
```

## Decrypt

```bash
$ docker-compose run --rm rails ecs_deployer decrypt --value='${[VALUE]}'
Decrypted value: ...
```