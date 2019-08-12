## Command base deploy

### Run task

```
# help
$ docker-compose run --rm rails thor genova:deploy help run-task

# e.g.
$ docker-compose run --rm rails thor genova:deploy run-task -r {repository} -c {cluster} -t {run task}
```
Please add `run_tasks` setting to [deploy.yml](https://github.com/metaps/genova/wiki/Deploy-configuration).

### Service deploy

```
# help
$ docker-compose run --rm rails thor genova:deploy help service

# e.g.
$ docker-compose run --rm rails thor genova:deploy -r {repository} -c {cluster} -s {service}
```

### Scheduled task deploy

```
# help
$ docker-compose run --rm rails thor genova:deploy help scheduled-task

# e.g.
$ docker-compose run --rm rails thor genova:deploy scheduled-task -r {repository} -c {cluster} --scheduled_task_rule={scheduled_task_rule} --scheduled_task_target={scheduled_task_target}
```