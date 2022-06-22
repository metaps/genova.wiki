Secret values can be passed to environment variables using SSM or Secret Manager.

## Using SSM Parameter Store

First, register secret value in SSM parameter store.

* https://docs.aws.amazon.com/cli/latest/reference/ssm/put-parameter.html

SSM parameter can be specified in `environment` of task definition.

```yaml
container_definitions:
  - name: app
    secrets:
      - name: MYSQL_PASSWORD
        value_from: production/database/password/master
```

## Using System Manager

First, register secret value in Secret Manager.

* https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/put-secret-value.html

Specify the ARN of the Secret Manager in the `value_from` field.

```yaml
container_definitions:
  - name: app
    secrets:
      - name: MYSQL_PASSWORD
        value_from: "arn:aws:secretsmanager:{region}:***:secret:/mysql_password"
```

## Using KMS (Deprecated)

*Embedding of KMS keys to encrypt secret values is deprecated. Use of SSM parameter store or System manager is strongly recommended.*

First, create KMS alias key for encryption.

* https://docs.aws.amazon.com/cli/latest/reference/kms/create-key.html
* https://docs.aws.amazon.com/cli/latest/reference/kms/create-alias.html

```shell
# Encrypt
$ docker-compose run --rm rails thor genova:env encrypt --master-key=[KMS ALIAS NAME] --value=[VALUE]
Encrypted value: ${...}

# Decrypt
$ docker-compose run --rm rails thor genova:env decrypt --value='${...}'
Decrypted value: xxx
```

Encrypted value can be specified in `environment` of task definition.

```yaml
container_definitions:
  - name: app
    environemnt:
      - name: MYSQL_PASSWORD
        value: ${...}
```
