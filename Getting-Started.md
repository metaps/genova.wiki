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
$ cp config/settings.yml config/settings.local.yml

# Rewrite environment variable.
$ cp .env.default .env

$ docker-compose build
$ docker-compose up
```

* [env configuration](https://github.com/metaps/genova/wiki/env-configuration)