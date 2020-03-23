By creating a Slack app, you can interactively deploy from Slack to ECS.

**genova does not currently support Slack OAuth 2.0. Slack apps should be created in classic mode.**
https://api.slack.com/apps?new_classic_app=1

<img src="https://raw.githubusercontent.com/wiki/metaps/genova/assets/images/slack_deploy.png" width="50%">

1. Create Slack app (Classic mode).
    * `Features - Interactivity & Shortcuts`
        * Turn on `Interactivity` toggle.
            * `Requests URL`: `https://{HOST}/api/v1/slack/post`
        * Press `Save changes`
    * `Features - OAuth & Permissions`
        * `Redirect URLs`
            * Press `Add New Redirect URL`
                * `Redirect URLs`: `https://{HOST}/api/v1/slack/auth`
                * Press `Add` and `Save URLs`
        * `Scopes`
            * Add `bot` from `Add an OAuth Scope`.
    * `Features - App Home`
        * `First, add a legacy bot user`
            * Open `Add legacy Bot User`
                * `Display name`: Bot name (e.g. `genova`)
                * `Default username`: Bot user name (e.g. `genova`)
            * Press `Add`
        * `How Your App Displays`
            * Turn on `Always Show My Bot as Online` toggle.

2. Open `.env` file and add app's credentials.
    * `SLACK_CLIENT_ID`
    * `SLACK_CLIENT_SECRET`
    * `SLACK_CHANNEL` (Deploy channel)
    * `SLACK_VERIFICATION_TOKEN`

3. Execute following command.
    ```
    $ docker-compose stop && docker-compose up -d`.
    ```
4. App authentication.
    * `Settings - Manage Distribution`
        * Please open `Sharable URL` in your browser.
            * Press `Allow`.
            * If authentication is successful, `team_id` will be retrieved.
5. Get OAuth token.
    * `Features - OAuth & Permissions`
        * Add value of `Bot User OAuth Access Token` to `SLACK_API_TOKEN` of `.env` file.
6. Execute following command.
    ```
    $ docker-compose stop && docker-compose up -d
    ```
7. Open deployment channel and add Bot from `Add app`.　Make sure that help is displayed by typing `{bot name} help`.
