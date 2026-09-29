## Workflow registration and execution

Workflow allows you to step through multiple services and stand-alone tasks in a single liner.
To use workflows, define workflows in the genova configuration file.

```yaml
# config/settings.local.yml
workflows:
  - name: staging_release
    steps:
      - repository: app
        branch: release
        cluster: production
        type: run_task
        resources:
          - db_migrate
      - repository: app
        branch: release
        cluster: production
        type: scheduled_task
        resources:
          # Scheduled tasks are specified by separating the scheduling rule and target with a colon.
          - schedule_rule:target
      - repository: app
        branch: release
        cluster: production
        type: service
        resources:
          - api
          - admin
```

To enable the settings, you need to restart container.

If you want to run the workflow in the CLI, execute the following command.
The steps defined in the workflow are executed synchronously and sequentially.
If an error occurs during the execution of a step, subsequent processing will be aborted.

```
$ docker compose run --rm rails thor genova:deploy workflow --name staging_release
```

Workflow can also be used in Slack.

<img width="418" alt="209468993-431e9a03-a521-4193-953d-9b0e64ac63b1" src="https://user-images.githubusercontent.com/1632478/209984770-957724be-8c79-4663-8d99-353b3b5445cf.png">

You can also check the definition of the workflow from the web console.

<img width="1598" alt="Screenshot_2023-10-07_at_19_53_30" src="https://github.com/metaps/genova/assets/1632478/3dbcc135-acf0-4f2a-8280-1d9b01c67095">

## Select a branch for each step

The `branch` defined on a step is the default, not a fixed value.
When a workflow is deployed from Slack, the confirmation message shows a branch select under every step, preselected with that step's `branch`.
Pressing [Deploy] without touching them deploys the branches written in the configuration file, so nothing has to be changed to keep the previous behaviour.

Each select applies to its own step only. Steps left untouched keep the branch from the configuration file, so a single step can be deployed from a topic branch while the rest of the workflow stays on its usual branch.

Deploying from the CLI always uses the `branch` defined on each step. There is no branch selection.

## Identify `deploy.yml` with alias

A repository can hold more than one `config/deploy.yml` — for example a monorepo where each directory is deployed separately.
Register each of them in `github.repositories` with its own `base_path`, and give each entry a unique `alias`.

```yaml
# config/settings.local.yml
github:
  repositories:
    - name: app
      base_path: ./api
      alias: app (api)
    - name: app
      base_path: ./admin
      alias: app (admin)
```

A step names the repository with `repository` and the `deploy.yml` to read with `alias`.
`cluster` and `resources` are resolved against the `deploy.yml` found under that entry's `base_path`, so a step that omits `alias` while several entries share the same `name` cannot tell them apart.

```yaml
# config/settings.local.yml
workflows:
  - name: staging_release
    steps:
      - repository: app
        alias: app (api)
        branch: release
        cluster: production
        type: service
        resources:
          - api
      - repository: app
        alias: app (admin)
        branch: release
        cluster: production
        type: service
        resources:
          - admin
```

`alias` is optional. A repository with a single `deploy.yml` at its root needs only `repository`.

## Execute step asynchronously

By specifying the `async_wait` parameter to the `step`, genova can perform asynchronous sequential updates without waiting for the service replacement specified by `resources` to complete.

*Note that if you deploy from the CLI with `async_wait` enabled, you will not be able to obtain error details even if an error occurs during task switching under some reason (for deployments from Slack, the error is notified to Slack asynchronously).*

```yaml
# config/settings.local.yml
workflows:
  - name: staging_release
    steps:
      - repository: app
        branch: release
        cluster: production
        type: service
        resources:
          - api
          - admin

        # Currently only services can specify async_wait.
        async_wait: true
```

Polling is asynchronous, so you can see on the web console that multiple services are being updated at the same time.

<img width="1413" alt="209469603-115c5aec-4c3a-4974-8951-6c6634271d5e" src="https://user-images.githubusercontent.com/1632478/209985203-80d24ac9-1ebc-4276-94cb-0db3d27627d8.png">

