## Overview

genova is integrated package for deploying applications to ECS. You can deploy services, execute tasks, and execute scheduled tasks.
As deployment method, interactive deployment using Slack, CLI, or continuous delivery with GitHub is supported.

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