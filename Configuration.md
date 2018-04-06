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
    production:
      containers:
      - name: web
        build:
          context: ../etc/docker/web
      - name: app
        build:
          context: ..
          args:
            MYSQL_HOST: ***.***.***.***
            MYSQL_DATABASE: ***
            MYSQL_USER: ***
            MYSQL_PASSWORD: '${***}'

  # Scheduled task definition (Optional)
  scheduled_tasks:
  - rule: sitemap_refresh
    expression: 'cron(* * * * ? *)'
    targets:
    - name: production
      depend_service: production
      path: ./deploy/production.yml

      # (Optional)
      task_count: 1

      # (Optional)
      overrides:
      - name: app
        command:
        - "rake"
        - "sitemap:refresh"
        environment:
        - FOO: 'bar'
```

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