## Overview

genova is integrated package for deploying applications to ECS. You can deploy services, execute tasks, and execute scheduled tasks.
As deployment method, interactive deployment using Slack, CLI, or continuous delivery with GitHub is supported.
When deployment starts, genova starts building by following steps.

1. Get target repository code
2. Find Dockerfile from `config/deploy.yml`
3. Build Docker and create image
4. Create new task
5. Send image to ECR based on new task revision
6. Request ECS task update
7. ECS switches to new task

## Application directory structure

Please place following files in your application.

```
- config
  # Deploy configuration
  - deploy.yml

  - deploy
    # Task configuration
    - development.yml
    - staging.yml
    - production.yml
```

* [Deploy configuration](https://github.com/metaps/genova/wiki/Deploy-configuration)
* [Task configuration](https://github.com/metaps/genova/wiki/Task-configuration)

## Setup genova

```
# Please specify GitHub repository account in github.account.
$ cp config/settings.yml config/settings.local.yml
$ cp .env.default .env

$ docker-compose build
$ docker-compose up
```

* [env configuration](https://github.com/metaps/genova/wiki/env-configuration)

You can access console at `http://localhost:3000`.