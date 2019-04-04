Please deployment setting in `config/deploy.yml` file.

## Sample

```yaml
# Automatic deployment with GitHub push notification (Optional)
auto_deploy:
- branch: master
  cluster: sandbox
  service: production

# Service deployment (Required)
clusters:

  # Cluster name (Required)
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

    # Scheduled task definition (Optional)
    scheduled_tasks:
      - rule: sitemap_refresh
        expression: "cron(* * * * ? *)"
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
              - "rake"
              - "sitemap:refresh"
            environment:
              - FOO: bar
```