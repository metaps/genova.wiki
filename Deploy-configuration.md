You need to place `config/deploy.yml` in the repository to be deployed. In the configuration file, deploy settings related to services, Run task, and Scheduled task are configured.

* If you want to know what parameters can be defined in the configuration file, check the [JSON Schema](https://github.com/metaps/genova/blob/develop/lib/autoloads/genova/config/validator/deploy_config.json).

## Sample configuration

### Auto deploy

To deploy automatically using GitHub Actions/Webhook, you need to set `auto_deploy`.

```yaml
# config/deploy.yml
auto_deploy:
  # Specifying a branch supports full or partial matching. Specify '*' if you want all branches to be covered.
  # If you include an asterisk, the string must be enclosed in quotes.
  - branch: 'feature/*'

    # Defines the order in which deployments are executed.
    # The name to be specified for `resources` must be defined in `config/deploy.yml`.
    steps:
      - cluster: staging-app
        type: run_task
        resources:
          - db_migrate
      - cluster: staging-app
        type: service
        resources:
          - backend

        # If true, services are updated sequentially without waiting for the service replacement to complete (only for `type: service`).
        async_wait: true

      - cluster: staging-app
        type: scheduled_task
        resources:
          # Scheduled tasks are specified by separating the scheduling rule and target with a colon.
          - schedule_rule:target
```

### Service

```yaml
# config/deploy.yml
clusters:
  - name: production
    services:
      # Service name
      backend:
        containers:
          - name: nginx
            build:
              context: ..
              dockerfile: docker/nginx/Dockerfile

              # Build arguments (Optional)
              args:
                MYSQL_HOST: ***.***.***.***
                MYSQL_DATABASE: ***
                MYSQL_USER: ***

                # KMS-encrypted values can be compounded at build time.
                # (This feature has been deprecated. use `secret_args`.)
                MYSQL_PASSWORD: ${***}

              secret_args:
                # Secret parameters used at build time can also be obtained from the Parameter Store or the Secrets Manager.
                # https://github.com/metaps/genova/wiki/Encryption-of-environment-variables
                MYSQL_PASSWORD: {ARN or NAME}

          - name: rails
            build:
              context: ..
              dockerfile: docker/rails/Dockerfile
        path: ./deploy/production.yml

        # (Optional)
        desired_count: 1

        # (Optional)
        force_new_deployment: true

        # (Optional)
        minimum_healthy_percent: 100

        # (Optional)
        maximum_percent: 200

        # (Optional)
        health_check_grace_period_seconds: 300

        # (Optional)
        container_overrides:
          - name: rails
            command:
              - "bundle"
              - "exec"
              - "puma"
              - "-C"
              - "config/puma.rb"
            environment:
              - RAILS_ENV: production
              - WEB_CONCURRENCY: 3
            environment_from_files:
              - ./deploy/env/common.env
              - ./deploy/env/production.yml
            secrets:
              - DATABASE_URL: arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/database_url
            secrets_from_files:
              - ./deploy/secrets/production.env

        # (Optional)
        latest_submodule: true
```

`container_overrides` for services are merged into `task_overrides.container_definitions` before the task definition is registered.
This is useful when you want to keep a common task definition file and override only a specific container for each service.

### Scheduled task

```yaml
# config/deploy.yml
clusters:
  - name: production
    # Scheduled task configuration
    scheduled_tasks:
      - rule: sitemap_refresh
        expression: "cron(* * * * ? *)"

        # (Optional)
        enabled: true

        # (Optional)
        description: Greeting
        targets:
          - name: production
            # (Optional)
            depend_service: production

            containers:
              - name: container
                build:
                  context: ..
                  dockerfile: docker/rails/Dockerfile

            # Task definition path
            path: ./deploy/production.yml

            # "EC2" or "FARGATE" (Optional)
            launch_type: EC2

            # Required if network mode is awsvpc
            network_configuration:
              awsvpc_configuration:
                subnets:
                  - subnet-***

                # (Optional)
                security_groups:
                  - sg-***

                # (Optional)
                assign_public_ip: DISABLED

            # (Optional)
            desired_count: 1

            # (Optional)
            description: Greeting

            # Override task role (Optional)
            task_role: EcsTaskExecutionRole

            # CloudWatch Events IAM role (Optional)
            cloudwatch_event_iam_role: ecsEventsRole

            # (Optional)
            container_overrides:
              - name: app
                command:
                  - "rake"
                  - "sitemap:refresh"
                environment:
                  - FOO: bar
                environment_from_files:
                  - ./deploy/env/common.env
                  - ./deploy/env/sitemap.yml
                secrets:
                  - API_TOKEN: arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/api_token
                secrets_from_files:
                  - ./deploy/secrets/sitemap.env

            # (Optional)
            latest_submodule: true
```

### Run task

```yaml
# config/deploy.yml
clusters:
  # Cluster name
  - name: production
    run_tasks:
      # Task name
      greeting:
        containers:
          # Container name must match name of task definition.
          # https://github.com/metaps/genova/wiki/Task-definition
          - name: rails
            build:
              # Image build relative path
              context: ..

              # Relative path of Dockerfile from context (Optional)
              dockerfile: docker/rails/Dockerfile
        # Task definition path
        path: ./deploy/production.yml

        # "EC2" or "FARGATE" (Optional)
        launch_type: EC2

        # (Optional)
        desired_count: 1

        # (Optional)
        group: greeting

        # Required if network mode is awsvpc
        network_configuration:
          awsvpc_configuration:
            subnets:
              - subnet-***

            # (Optional)
            security_groups:
              - sg-***

            # (Optional)
            assign_public_ip: DISABLED

        # (Optional)
        container_overrides:
          - name: rails
            command:
              - "echo"
              - "Hello!"
            environment:
              - RAILS_ENV: production
            environment_from_files:
              - ./deploy/env/common.env
              - ./deploy/env/greeting.yml
            secrets:
              - DATABASE_URL: arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/database_url
            secrets_from_files:
              - ./deploy/secrets/common.env

        # (Optional)
        latest_submodule: true
```

## Tips

### Override task definitions

When using a common task definition for multiple services or Scheduled tasks, you may want to change some parameters (e.g., memory size allocated to containers) depending on the task to be executed.
In such cases, the `task_overrides` parameter can be used to override the task definition.

```yaml
# config/deploy.yml
clusters:
  - name: production
    run_tasks:
      greeting:
        containers:
          - name: rails
            build:
              context: ..
        path: ./deploy/production.yml
        task_overrides:
          container_definitions:
            - name: rails
              memory: 2048
```

This setup uses the `./deploy/production.yml` file, but overwrites the rails container with 2GiB of memory.

### Use external files in `container_overrides`

You can load environment variables and secrets for `container_overrides` from external files.
This is useful when the same set of values is shared by multiple services/tasks, or when you want to keep `deploy.yml` compact.

Supported keys:

* `environment`: inline environment variables
* `secrets`: inline ECS secrets (`value_from`)
* `environment_from_files`: load environment variables from files
* `secrets_from_files`: load secrets from files

Supported file extensions:

* `.env`
* `.dotenv`
* `.yml`
* `.yaml`

Path resolution:

* Relative paths are resolved from the repository's `config/` directory.
* For example, `./deploy/env/common.env` means `config/deploy/env/common.env`.

Merge order:

1. Files are loaded in the order they are listed.
2. If the same key appears more than once, the later file wins.
3. Inline `environment` / `secrets` values in `deploy.yml` override values loaded from files.

Examples:

```dotenv
# config/deploy/env/common.env
RAILS_LOG_TO_STDOUT=true
LOG_LEVEL=info
```

```yaml
# config/deploy/env/production.yml
APP_ENV: production
LOG_LEVEL: warn
```

```dotenv
# config/deploy/secrets/production.env
DATABASE_URL=arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/database_url
REDIS_URL=arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/redis_url
```

```yaml
container_overrides:
  - name: app
    environment_from_files:
      - ./deploy/env/common.env
      - ./deploy/env/production.yml
    environment:
      - LOG_LEVEL: debug
      - WEB_CONCURRENCY: 3
    secrets_from_files:
      - ./deploy/secrets/production.env
    secrets:
      - API_TOKEN: arn:aws:ssm:ap-northeast-1:123456789012:parameter/app/production/api_token
```

In the example above, the final value of `LOG_LEVEL` becomes `debug`.

Notes:

* Numeric and boolean values loaded from YAML are converted to strings before they are passed to ECS.
* For `run_tasks` and `scheduled_tasks`, `environment` is sent as a runtime container override.
* For `services`, and also for any `secrets` override, the values are merged into the task definition before it is registered.
* `secrets` and `secrets_from_files` are useful when you want to override container secrets without editing the base task definition file directly.

### Reduce YAML code

In YAML, anchors and aliases can be used to reduce the number of lines of code.

```yaml
# config/deploy.yml
clusters:
  scheduled_tasks:
    - rule: foo
      expression: "cron(0 0 * * ? *)"
      targets:
        - name: foo
          launch_type: FARGATE
          network_configuration: &network_configuration
            awsvpc_configuration:
              subnets:
                - ***
              security_groups:
                - ***
          ...
    - rule: bar
      expression: "cron(0 0 * * ? *)"
      targets:
        - name: bar
          launch_type: FARGATE
          network_configuration:
            <<: *network_configuration
          ...
```