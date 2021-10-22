In this section, will show you how to deploy interactively from Slack.
To set up a Slack deployment, you need to have permission to create a Slack app.

<img src="https://user-images.githubusercontent.com/1632478/105636936-023ffb00-5eae-11eb-8574-7eb217b29812.png" width="80%">

## Integration

1. Create a new app from Slack app.
    * https://api.slack.com/apps
2. Change settings of Slack app as follows.
    * Features - Interactivity & Shortcuts
        * Turn on `Interactivity` toggle.
        * `Requests URL`: `https://{HOST}/api/v2/slack/post`
        * Press `Save changes`
    * Features - OAuth & Permissions
        * OAuth Tokens & Redirect URLs
            * Redirect URLs
                * Press `Add New Redirect URL`
                    * `Redirect URLs`: `https://{HOST}/api/v2/slack/auth`
                    * Press `Add` and `Save URLs`
            * Press `Install to workspace`.
        * Scopes
            * Bot Token Scopes
                * Press `Add an OAuth Scope` to add `app_mentions:read`, `chat:write`, `users:read`. 
                * Press `Install to Workspace`
    * Features - App Home (Optional)
        * Your App’s Presence in Slack
            * Turn on `Always Show My Bot as Online` toggle.
3. Open Slack and add app to channel where you want to add the deploy bot.
4. Open `.env` file and add app's credentials.
    * `SLACK_API_TOKEN`: Specify `Bot User OAuth Access Token` on `OAuth & Permissions` page.
    * `SLACK_CHANNEL`: Slack channel to use for deployment.
    * `SLACK_CLIENT_ID`: Specify `Client ID` on `Basic Information` page.
    * `SLACK_CLIENT_SECRET`: Specify `Client Secret` on `Basic Information` page.
    * `SLACK_SIGNING_SECRET`: Specify `Signing Secret` on `Basic Information` page.
    * `SLACK_VERIFICATION_TOKEN`: Specify `Verification Token` on `Basic Information` page.
5. Execute following command.
    ```shell
    $ docker-compose stop && docker-compose up -d
    ```
6. Change settings of Slack app as follows.
    * Settings - Manage Distribution
        * Share Your App with Your Workspace
            * Press `Add to Slack`.
            * If authentication is successful, a JSON containing `team_id` will be returned.
    * Features - Event Subscriptions
        * Turn on `Enable Events` toggle.
        * `Requests URL`: `https://{HOST}/api/v2/slack/event`
        * Press `Subscribe to bot events`.
        * Press `Add Bot User Event` and add `app_mention`.
        * Press `Save changes`
7. Open deployment channel in Slack. Type `@{BOT} help` and if you see help, you've succeeded!