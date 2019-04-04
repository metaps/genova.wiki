Please deployment setting in `config/deploy.yml` file.

## Sample

```yaml
# Automatic deployment with GitHub push notification (Optional)
auto_deploy:
- branch: master
  cluster: sandbox
  service: production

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
          - name: web
            build:
              context: ../etc/docker/web

              # Build source path (Optional)
              base_path: ../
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