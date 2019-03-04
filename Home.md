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