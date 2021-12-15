By using GitHub's webhook feature, you can automatically deploy any service triggered by a push.

1. Please add Webhook on GitHub. Open `Settings` -> `Webhooks` in repository page on GitHub.

    * Payload URL: `https://{YOUR_HOST}/api/v2/github/push`
    * Content type: `application/json`
    * Secret: Specify the authentication key to allow requests from GitHub. The key can be set to any alphanumeric value.
    * Which events would you like to trigger this webhook?: `Just the push event.`
    * Active: Checked
2. Register the value set in GitHub's Secret into `config/settings.local.yml`.
```
github:
  secret_key: ***
```
3. Add [`auto_deploy`](https://github.com/metaps/genova/wiki/Deploy-configuration#auto-deploy) parameter to `deploy.yml`.

4. Finally, restart genova to enable automatic deployment.
```shell
$ docker-compose restart
```