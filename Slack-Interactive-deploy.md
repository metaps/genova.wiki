
If you want to deploy from Slack, you need to create a [Slack app](https://api.slack.com/apps).

<img src="https://raw.githubusercontent.com/wiki/metaps/genova/assets/images/slack_deploy.png" width="50%">

1. Create　Slack app.
    * `Features - Interactive Components`
      * Change toggle On
      * `Request URL`: `https://{HOST}/api/v1/slack/post`
      * Press `Save changes`
    * `Features - Bot Users`
      * `Display name`: Your Bot name (e.g. `genova`)
      * `Default username`: Your Bot name
      * `Always Show My Bot as Online`: `On`
      * Press `Add a Bot User`
    * `Features - OAuth & Permissions`
      * `Install App to Workspace`
        * In Authorize page, specify deploy channel to activate Bot.
      * `Redirect URLs`
　　　　　* `Redirect URLs`: `https://{HOST}/api/v1/slack/auth`
2. Open `.env` file and add value displayed in Slack app.
    * `SLACK_CLIENT_ID`
    * `SLACK_CLIENT_SECRET`
    * `SLACK_API_TOKEN` (`Features - OAuth & Permissions - Bot User OAuth Access Token`)
    * `SLACK_CHANNEL`
    * `SLACK_VERIFICATION_TOKEN`
3. Execute `docker-compose stop` and `docker-compose up -d`.
4. App authentication.
  * `Settings - Manage Distribution`
    * Please open `Sharable URL` in your browser.
      * In Authorize page, specify deploy channel to activate Bot.

You can execute deploy command with slack.

```
@{YOUR_BOT} help
```
