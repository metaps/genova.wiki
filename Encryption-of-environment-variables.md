Secret values can be passed to environment variables using SSM or KMS.

## When using KMS

### Encrypt

First, create KMS alias key for encryption.

* https://docs.aws.amazon.com/cli/latest/reference/kms/create-key.html
* https://docs.aws.amazon.com/cli/latest/reference/kms/create-alias.html

```bash
$ docker-compose run --rm rails thor genova:env encrypt --master-key=[KMS ALIAS NAME] --value='[VALUE]'
Encrypted value: ${...}
```

### Decrypt

```bash
$ docker-compose run --rm rails thor genova:env decrypt --value='${[VALUE]}'
Decrypted value: ...
```