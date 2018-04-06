## .env

| Environment name | Default | Required | Description |
| --- |----| --- | ---|
| GITHUB_PEM | ~/ssh/id_rsa | Yes | GitHus secret key. Key must be registered in `Deploy Keys` of GitHub.　|
| SECRET_KEY_BASE | | Yes | Rails secret key. |
| AWS_ACCOUNT_ID | | Yes | |
| AWS_REGION | ap-northeast-1 | Yes | |
| AWS_ACCESS_KEY | | No| (*1) |
| AWS_SECRET_KEY | | No | (*1) |
| GITHUB_OAUTH_TOKEN | | No | (*2) [GitHub access token](https://github.com/settings/tokens). Require `repo` authority. |
| GITHUB_SECRET_KEY | | No (*2) | Webhook secret key. |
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

* ※1:　Attach following policy to user or instance.
  * `AmazonEC2ContainerRegistryFullAccess`
  * `AmazonECS_FullAccess`
* ※2: Required if using GitHub deployment. 
* ※3: Required if using Slack deployment. Value can be checked with slack app console.

## config/deploy.yml

### Sample
```yaml
# クラスタ名 [※1]
cluster: www

# GitHub Pushイベント連携 [Optional]
auto_deploy:
  branches:
    # developブランチがpushされた時にdevelopment(サービス)環境のデプロイを開始
    develop: development

# タスクのスケジューリング [Optional]
scheduled_tasks:
- rule: curl
  expression: 'cron(* * * * ? *)'
  targets:
    # サービス名
  - service: development
    path: ./deploy/development.yml
    # [Optional]
    role: ecsEventsRole
    # [Optional]
    task_role: xxx
    # [Optional]
    task_count: 1
    # [Optional]
    overrides:
    - name: rails
      # [Optional]
      environment:
      - KEY: VALUE
      # [Optional]
      command:
      - "curl"
      - "http://xxx/"

# サービスとDockerfileのマッピング [Required]
ecs_containers:
  default: &default
    nginx:
       build: ../etc/docker/nginx
  development:
    <<: *default
    php:
      # buildパラメータはCompose file version2に相当
      build:
        context: ..
        args:
          PHP_ENV: development
  staging:
    <<: *default
    php:
      build:
        context: ..
        args:
          PHP_ENV: staging
  production:
    <<: *default
    php:
      build:
        context: ..
        dockerfile: Dockerfile
        args:
          PHP_ENV: production
          # KMSで暗号化した値を設定可能
          CF_PATH: ${xxx}

# サービスとデプロイ環境のマッピング [Optional、※2]
service_mappings:
  # development環境をwww-developmentサービスにマッピング
  development: www-development
  staging: www-staging
  production:
    # [※1]
    cluster: www
    service: www-production
```
* ※1: `cluster` 、 `service_mappings.{environment}.cluster` のいずれかは必須。
* ※2: 未指定時は `サービス名=環境名` として扱われる。

## config/deploy/{environment}.yml

指定可能なパラメータは [Task Definition Parameters](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html) を参照。

### Sample
```yaml
family: my-development
task_role_arn: ''
network_mode: bridge
container_definitions:
- name: rails
  image: xxx.dkr.ecr.ap-northeast-1.amazonaws.com/xxx:{{tag}}
  memory: 512
  essential: true
  environment:
  - name: AWS_ACCESS_KEY_ID
    value: ${xxx}
  - name: AWS_SECRET_ACCESS_KEY
    value: ${xxx}
  - name: RAILS_ENV
    value: development
  - name: MYSQL_DB_NAME
    value: my_development
  - name: MYSQL_DB_USER
    value: root
  - name: MYSQL_ROOT_PASSWORD
    value: ${xxx}
  - name: MYSQL_HOST
    value: xxx
  - name: REDIS_HOST
    value: xxx
  - name: REDIS_DB
    value: 0
  - name: SECRET_KEY_BASE
    value: ${xxx}
  - name: RAILS_LOG_TO_STDOUT
    value: enabled
  - name: API_CLOUD_CONNECT
    value: true
  - name: API_CACHE_STORE
    value: true
  readonly_root_filesystem: false
  log_configuration:
    log_driver: fluentd
    options:
      fluentd-address: log.xxx.xxx:24224
      fluentd-async-connect: "true"
      tag: docker.xxx
- name: nginx
  image: xxx.dkr.ecr.ap-northeast-1.amazonaws.com/xxx:{{tag}}
  memory: 256
  port_mappings:
  - container_port: 80
    host_port: 0
    protocol: tcp
  essential: true
  environment:
    - name: NGINX_ENV
      value: development
  readonly_root_filesystem: false
  log_configuration:
    log_driver: fluentd
    options:
      fluentd-address: log.xxx.xxx:24224
      fluentd-async-connect: "true"
      tag: docker.xxx
  volumes_from:
    - source_container: rails
```