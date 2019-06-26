Please deployment setting in `config/deploy.yml` file.

## Example

```yaml
# Automatic deployment with GitHub push notification (Optional)
auto_deploy:
- branch: master
  cluster: sandbox
  service: production

# Give name to deployment command. (Optional)
targets:
  - name: production
    cluster: sandbox
    service: production
  - name: production-sitemap-refresh
    cluster: sandbox
    scheduled_task_rule: sitemap_refresh
    scheduled_task_target: production

# Target clusters
clusters:

  # Cluster name
  - name: sandbox

    # Target services (Optional)
    services:

      # Service name
      production:

        # Container composition
        containers:

          # Container name must match name of task definition.
          # https://github.com/metaps/genova/wiki/Task-definition
          - name: web
            build:
              # Image build relative path 
              context: ..
              # Relative path of Dockerfile from context (Optional)
              dockerfile: Dockerfile
          - name: app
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
        path: ./deploy/canary.yml

    # Scheduled task definition (Optional)
    scheduled_tasks:
      - rule: sitemap_refresh
        expression: "cron(* * * * ? *)"
        targets:
        - name: production

          # (Optional)
          depend_service: production

          # Container definitions
          containers:
            ...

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