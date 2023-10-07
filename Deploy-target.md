Setting deployment target to `config/deploy.yml` makes deployment easier.

```yaml
# config/deploy.yml
targets:
  - name: db-migrate
    cluster: production-app
    run_task: 'db:migrate'
  - name: web
    cluster: production-app
    service: web
  - name: sitemap-refresh
    cluster: production-app
    scheduled_task_rule: sitemap_refresh
    scheduled_task_target: production
```

## CLI Deploy

```shell

# Scheduled task
$ docker-compose run --rm rails thor genova:deploy scheduled-task -r {repository} -t=sitemap-refresh -b develop

# Service
$ docker-compose run --rm rails thor genova:deploy service -r {repository} -t=web -b develop

# Run task
$ docker-compose run --rm rails thor genova:deploy run-task -r {repository} -t=db-migrate -b develop
```

Targeting is also available for Slack deployments.