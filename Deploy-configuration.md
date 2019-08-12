Please deployment setting in `config/deploy.yml` file.

## Example

```yaml
# Give name to deployment command. (Optional)
targets:
  - name: production
    cluster: production-app
    service: backend
  - name: production-sitemap-refresh
    cluster: production-app
    scheduled_task_rule: sitemap_refresh
    scheduled_task_target: production

# Target clusters
clusters:

  # Cluster name
  - name: production-app

    # Run task configuration (Optional)
    run_tasks:
      # Run task name
      - name: greeting
        containers:
          - name: rails
            build:
              context: ..
        path: ./deploy/production.yml

　　　　　# Task deploy settings (Optional)
        # https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/ECS/Client.html#run_task-instance_method
        ecs_configuration:
          overrides:
            container_overrides:
              - name: rails
                command:
                  - "echo"
                  - "Hello!"

    # Service configuration (Optional)
    services:

      # Service name
      api:

        # Container composition
        containers:

          # Container name must match name of task definition.
          # https://github.com/metaps/genova/wiki/Task-definition
          - name: nginx
            build:
              # Image build relative path 
              context: ..
              # Relative path of Dockerfile from context (Optional)
              dockerfile: Dockerfile
          - name: rails
            build:
              context: ..

              # Build arguments (Optional)
              args:
                MYSQL_HOST: ***.***.***.***
                MYSQL_DATABASE: ***
                MYSQL_USER: ***

                # Private value can be encrypted with KMS
                # https://github.com/metaps/genova/wiki/Tips#encrypt-of-environment-variable
                MYSQL_PASSWORD: ${***}

        # Task definition path
        path: ./deploy/production.yml

    # Scheduled task configuration (Optional)
    scheduled_tasks:
      - rule: sitemap_refresh
        expression: "cron(* * * * ? *)"
        targets:
          - name: production

            # (Optional)
            depend_service: production

            # Container definitions
            containers:

            # Task definition path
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
                - FOO: bar
```