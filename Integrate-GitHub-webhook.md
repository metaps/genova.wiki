By using GitHub's webhook feature, you can automatically deploy any service triggered by a push.

1. Please add Webhook on GitHub. Open `Settings` -> `Webhooks` in repository page on GitHub.

    * Payload URL: `https://{YOUR_HOST}/api/v2/github/push`
    * Content type: `application/json`
    * Secret: `{GITHUB_SECRET_KEY}`
        * `GITHUB_SECRET_KEY` specifies the authentication key to allow requests from GitHub. The key can be configured with any alphanumeric characters.
    * Which events would you like to trigger this webhook?: `Just the push event.`
    * Active: Checked
2. Add GitHub access token to `.env`.
```
GITHUB_SECRET_KEY=***
```
3. Add `auto_deploy` parameter to `deploy.yml`.

```yaml
auto_deploy:
  # Watch branch
  - branch: {branch}
    # Deploy target cluster
    cluster: {cluster}

    # Deploy target service
    services:
      - {service}
```
4. Finally, restart genova to enable automatic deployment.
```shell
$ docker-compose restart
```