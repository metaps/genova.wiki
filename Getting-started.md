## Setup genova

genova can be started on a Docker basis.

```shell
$ git clone https://github.com/metaps/genova.git
$ cd genova

# Register the private key you need to clone the repository from GitHub.
$ vi .ssh/id_rsa
$ chmod 400 .ssh/id_rsa

# In settings.local.yml, you can customize the behavior settings of genova.
$ cp config/settings.yml config/settings.local.yml

# The .env file defines the configuration for starting genova.
$ cp .env.default .env

$ docker-compose build
$ docker-compose up
```

* [Environment configuration](https://github.com/metaps/genova/wiki/Environment-configuration)

## Setup deploy config

genova builds and deploys applications by cloning repositories on GitHub.
Please place the following files in the repository to be deployed.

```yaml
|- config/
  │ # Deploy configuration file.
  | # The Docker image and task definitions to be used for each deployment target are tied together.
  ├ deploy.yml
  └ deploy/
     │ # Task definition file.
     | # The created file name must be tied in deploy.yml.
     └ xxx.yml
```

* [Deploy configuration](https://github.com/metaps/genova/wiki/Deploy-configuration)
* [Task definition](https://github.com/metaps/genova/wiki/Task-definition)

## Deploy from the CLI

Try deploying ECS services first.

```
$ docker-compose run --rm rails thor genova:deploy service -r {repository} -c {cluster} -s {service}
```

The execution log would result in the following
If you deployed the service from the CLI, it may take several minutes before the results are returned, as genova waits for the task to switch to the new version.
```
$ docker-compose run --rm rails thor genova:deploy service -r backend -c staging -s api -b develop
Starting genova_base_1 ... done
Creating genova_rails_run ... done
I, [2023-03-16T18:30:52.415757 #1]  INFO -- : Begin transaction.
I, [2023-03-16T18:30:52.418364 #1]  INFO -- : Start deployment.
I, [2023-03-16T18:30:56.449010 #1]  INFO -- : Starting Git
I, [2023-03-16T18:30:56.449108 #1]  INFO -- : Git checkout: develop
...
I, [2023-03-16T18:31:02.385840 #1]  INFO -- : Deploy Status updated to Provisioning.
I, [2023-03-16T18:31:02.387667 #1]  INFO -- : Start deploy service.
I, [2023-03-16T18:31:06.561041 #1]  INFO -- : Building image...
I, [2023-03-16T18:31:06.565532 #1]  INFO -- : Detect Docker build path [/app/tmp/repos/metaps/backend/api]
I, [2023-03-16T18:31:06.573257 #1]  INFO -- : Execute command. [docker build -t staging-api-rails:latest -f /app/tmp/repos/metaps/backend/Dockerfile --label com.metaps.genova.build_key=*** -m 4096m .]
I, [2023-03-16T18:31:06.647497 #1]  INFO -- : Sending build context to Docker daemon  15.36kB
I, [2023-03-16T18:31:06.751571 #1]  INFO -- : Step 1/10 : FROM ***/***
...
I, [2023-03-16T18:31:07.048693 #1]  INFO -- : Successfully built ***
I, [2023-03-16T18:31:07.056884 #1]  INFO -- : Successfully tagged staging-staging-rails:latest
I, [2023-03-16T18:31:08.143157 #1]  INFO -- : Push the built image to the ECR. [***]
I, [2023-03-16T18:31:08.443186 #1]  INFO -- : Push the built image to the ECR. [***]
I, [2023-03-16T18:31:10.496260 #1]  INFO -- : Deploy Status updated to Deploying.
I, [2023-03-16T18:31:10.498023 #1]  INFO -- : Update service task. (***)
I, [2023-03-16T18:31:10.741240 #1]  INFO -- : Monitor ECR service update status in synchronous mode.
I, [2023-03-16T18:31:10.742833 #1]  INFO -- : You can stop monitoring by pressing Ctrl+C.
I, [2023-03-16T18:31:12.772439 #1]  INFO -- : Start monitoring.
I, [2023-03-16T18:31:12.776298 #1]  INFO -- : ------------------------------------------------------------------------------------------------
...
I, [2023-03-16T18:33:00.709764 #1]  INFO -- : Service is being updated... [1/1] (105s elapsed)
I, [2023-03-16T18:33:00.712934 #1]  INFO -- : New task: ***
I, [2023-03-16T18:33:00.714993 #1]  INFO -- : Current services:
I, [2023-03-16T18:33:00.717092 #1]  INFO -- : - Task ARN: ***
I, [2023-03-16T18:33:00.719394 #1]  INFO -- :   Task definition ARN: *** [RUNNING]
I, [2023-03-16T18:33:00.721230 #1]  INFO -- : ------------------------------------------------------------------------------------------------
...
I, [2023-03-16T18:33:08.212382 #1]  INFO -- : Deployment is complete.
I, [2023-03-16T18:33:08.214240 #1]  INFO -- : Complete the transaction.
```

## Access to Web console

genova provides a web console for checking deployment status. To access the console, open `http://localhost:3000`.

<img src="https://raw.githubusercontent.com/wiki/metaps/genova/assets/images/console_index.png" width="80%">

The web console also allows you to view deployment history as well as the latest deployed version for each service and scheduled task.

<img src="https://raw.githubusercontent.com/wiki/metaps/genova/assets/images/console_show.png" width="80%">

_If you allow access to the web console via the Internet, be sure to restrict the accessible members via ALB (Amazon Cognito or IP authentication) or proxy.
However, if you are deploying Slack/GitHub integration, do not restrict the `/api/*` path as it accepts callbacks.
the API uses its own authentication logic to restrict the requestor._

