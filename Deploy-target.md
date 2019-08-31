Setting deployment target to `deploy.yml` makes deployment easier.

```
targets:
  - name: db-migrate
    cluster: production-app
    run_task: 'db:migrate'
  - name: production
    cluster: production-app
    service: web
  - name: production-sitemap-refresh
    cluster: production-app
    scheduled_task_rule: sitemap_refresh
    scheduled_task_target: production
```

## CLI Deploy

```
$ docker-compose run --rm rails thor genova:deploy target -r {repository} -t=staging -b develop
```
