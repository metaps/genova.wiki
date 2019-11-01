
If you want to deploy from Slack, you need to create a [Slack app](https://api.slack.com/apps).

<img src="https://raw.githubusercontent.com/wiki/metaps/genova/assets/images/slack_deploy.png" width="50%">

1. Create　Slack app.
    * `Features - Interactive Components`
        * Change toggle On
            * `Request URL`: `https://{HOST}/api/v1/slack/post`
        * Press `Save changes`
    * `Features - Bot Users`
        * Press `Add a Bot User`
            * `Display name`: Your Bot name (e.g. `genova`)
            * `Default username`: Your Bot user name
            * `Always Show My Bot as Online`: `On`
        * Press `Add Bot User`
    * `Features - OAuth & Permissions`
        * `Redirect URLs`
            * Press `Add New Redirect URL`
                * `Redirect URLs`: `https://{HOST}/api/v1/slack/auth`
                * Press `Add` and `Save URLs`
2. Open `.env` file and add value displayed in Slack app.
    * `SLACK_CLIENT_ID`
    * `SLACK_CLIENT_SECRET`
    * `SLACK_CHANNEL`
    * `SLACK_VERIFICATION_TOKEN`
3. Execute `docker-compose stop && docker-compose up -d`.
4. App authentication.
    * `Settings - Manage Distribution`
        * Please open `Sharable URL` in your browser.
            * Press `Allow`.
            * If authentication is successful, `team_id` will be create.
5. Get OAuth token.
    * `Features - OAuth & Permissions`
        * Set value of `Bot User OAuth Access Token` to `SLACK_API_TOKEN` in `.env`.  
6. Execute `docker-compose stop && docker-compose up -d`.

You can execute deploy command with slack.

```
@{YOUR_BOT} help
```
