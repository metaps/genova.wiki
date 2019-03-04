## .env

| Environment name | Default | Required | Description |
| --- |----| --- | ---|
| GITHUB_PEM | ~/ssh/id_rsa | Yes | GitHus secret key. Key must be registered in `Deploy Keys` of GitHub.　|
| SECRET_KEY_BASE | | Yes | Rails secret key. |
| AWS_ACCOUNT_ID | | Yes | |
| AWS_REGION | ap-northeast-1 | Yes | |
| AWS_ACCESS_KEY | | No| Not recommended (*1) |
| AWS_SECRET_KEY | | No | Not recommended (*1) |
| GITHUB_SECRET_KEY | | No (*2) | Push used in request source authentication signature at deployment. |
| RAILS_ENV| development | Yes | |
| RAILS_SERVE_STATIC_FILES | true | Yes | |
| REDIS_HOST | redis | Yes | |
| REDIS_PORT | 6379 | Yes | |
| REDIS_DB | 0 | Yes | |
| SLACK_CLIENT_ID | | No (*3) | |
| SLACK_CLIENT_SECRET | | No (*3) | |
| SLACK_API_TOKEN | | No (*3) | |
| SLACK_VERIFICATION_TOKEN | | No (*3) | |
| SLACK_CHANNEL | | No (*3) | Slack notification channel |
| GENOVA_URL | http://localhost:3000 | Yes | Console URL |
| MONGO_HOST | mongo | Yes ||
| MONGO_PORT | 27017 | Yes | |
| MONGO_DB | bot-server_development | Yes | |
| MONGO_DB_TEST | bot-server_test | Yes | |

* ※1: Attach following policy to user or instance.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:DescribeLoadBalancers",
                "iam:GetRole",
                "iam:PassRole",
                "kms:*",
                "ecs:*",
                "elasticloadbalancing:DescribeTargetGroups",
                "ecr:*",
                "events:*"
            ],
            "Resource": "*"
        }
    ]
}
```
* ※2: Required if using GitHub deployment. 
* ※3: Required if using Slack deployment. Value can be checked with slack app console.

## config/deploy.yml

### Sample definition

```
# Automatic deployment with GitHub push notification (Optional)
auto_deploy:
- branch: master
  cluster: sandbox
  service: production

# Service deployment (Required)
clusters:
- name: sandbox
  # Service definition (Required)
  services:
    # Service name
    production:
      # Container composition
      containers:
        - name: web
          build:
            context: ../etc/docker/web
            # Build source path (Optional)
            base_path: ../
        - name: app
          build:
            context: ..
            args:
              MYSQL_HOST: ***.***.***.***
              MYSQL_DATABASE: ***
              MYSQL_USER: ***
              # Private value can be encrypted with KMS
              # https://github.com/metaps/genova/wiki/Tips#encrypt-of-environment-variable
              MYSQL_PASSWORD: ${***}

      # Task definition path (Required)
      path: ./deploy/canary.yml

      # (Optional)
      # https://docs.aws.amazon.com/sdkforruby/api/Aws/ECS/Client.html#create_service-instance_method
      formation:
        load_balancers:
          - target_group_arn: arn:aws:elasticloadbalancing:ap-northeast-1:***:targetgroup/***/***
            container_name: app
            container_port: 3000
        desired_count: 1
        role: ecsServiceRole
  # Scheduled task definition (Optional)
  scheduled_tasks:
    - rule: sitemap_refresh
      expression: 'cron(* * * * ? *)'
      targets:
      - name: production
        # (Optional)
        depend_service: production

        # Container definitions (Required)
        containers:
          ...

        # Task definition path (Required)
        path: ./deploy/production.yml

        # (Optional)
        task_count: 1

        # (Optional)
        overrides:
        - name: app
          command:
            - 'rake'
            - 'sitemap:refresh'
          environment:
            - FOO: bar
```

## Task definition file

For available parameters see [Task Definition Parameters](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html).

### Sample definition
```yaml
family: sandbox-productiton
task_role_arn: ''
network_mode: bridge
container_definitions:
- name: app
  image: ***.dkr.ecr.ap-northeast-1.amazonaws.com/sandbox-app-production:{{tag}}
  memory: 1024
  port_mappings:
  - container_port: 3000
    host_port: 0
    protocol: tcp
  essential: true
  environment:
  # Private value can be encrypted with KMS
  - name: SECRET_KEY
    value: ${***}
  readonly_root_filesystem: false
  log_configuration:
    log_driver: fluentd
    options:
      fluentd-address: ***:24224
      fluentd-async-connect: "true"
      tag: docker.sandbox-app-production
```

### Register new task

```
docker-compose run --rm rails thor genova:register-task -r {REPOSITORY} --path config/deploy/production.yml
```

### Encrypt of environment variable

First you need to create master key with [KMS](https://aws.amazon.com/kms/).

```bash
$ docker-compose run --rm rails ecs_deployer encrypt --master-key=[MASTER-KEY] --value='[VALUE]'
Encrypted value: ${...}
```

### Decrypt of environment variable

```bash
$ docker-compose run --rm rails ecs_deployer decrypt --value='${[VALUE]}'
Decrypted value: ...
```