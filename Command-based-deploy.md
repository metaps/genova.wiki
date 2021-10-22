## Update service

```
# Help
$ docker-compose run --rm rails thor genova:deploy help service

# Execution
$ docker-compose run --rm rails thor genova:deploy service -r {repository} -c {cluster} -s {service}

# Execution example
$ docker-compose run --rm rails thor genova:deploy service -r api -c production-app -s backend -b main
```

## Update scheduled task

```
# Help
$ docker-compose run --rm rails thor genova:deploy help scheduled-task

# Execution
$ docker-compose run --rm rails thor genova:deploy scheduled-task -r {repository} -c {cluster} --scheduled_task_rule={scheduled_task_rule} --scheduled_task_target={scheduled_task_target}

$ Execution example
$ docker-compose run --rm rails thor genova:deploy scheduled-task -r api -c production-app --scheduled_task_rule=sitemap_refresh --scheduled_task_target=production
```

## Execute the Run task

```
# Help
$ docker-compose run --rm rails thor genova:deploy help run-task

# Execution
$ docker-compose run --rm rails thor genova:deploy run-task -r {repository} -c {cluster} --run-task {run task}

# Execution example
$ docker-compose run --rm rails thor genova:deploy run-task -r api -c production-app --run-task greeting
$ docker-compose run --rm rails thor genova:deploy run-task -r api -c production-app --run-task greeting --override-container rails --override-command db:migrate
```
Please add `run_tasks` setting to [deploy.yml](https://github.com/metaps/genova/wiki/Deploy-configuration).
