Secret values can be passed to environment variables using SSM or KMS.

## When using KMS

### Encrypt

First, create [KMS key](https://docs.aws.amazon.com/cli/latest/reference/kms/create-key.html) for encryption.

```bash
$ docker-compose run --rm rails thor genova:env encrypt --master-key=[MASTER-KEY] --value='[VALUE]'
Encrypted value: ${...}
```

### Decrypt

```bash
$ docker-compose run --rm rails thor genova:env decrypt --value='${[VALUE]}'
Decrypted value: ...
```