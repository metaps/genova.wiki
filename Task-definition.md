The task definition needs to be placed in config/deploy/xxx.yml in the application repository. Please refer to the [Task definition parameters ](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html) for the supported parameters.

* The parameter names must be converted to snake_case format. For example, if it is requiresCompatibilities, please change it to requires_compatibilities.

## Sample

```yaml
# config/deploy/xxx.yml
family: frontend
network_mode: bridge
container_definitions:
- name: web
  image: ***.dkr.ecr.ap-northeast-1.amazonaws.com/frontend-web:{{tag}}
  memory: 512
  port_mappings:
  - container_port: 80
    host_port: 0
    protocol: tcp
  essential: true
  environment:
  # Private value can be encrypted with KMS
  - name: SECRET_KEY
    value: ${***}
  readonly_root_filesystem: false
  log_configuration:
    log_driver: fluentd
    options:
      fluentd-address: ***:24224
      fluentd-async-connect: "true"
      tag: docker.frontend-web
```

## Register new task

When registering ECS task, use `genova:register-task` command.

```
docker-compose run --rm rails thor genova:register-task -r {REPOSITORY} --path config/deploy/***.yml
```