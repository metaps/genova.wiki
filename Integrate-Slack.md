Integration with Slack allows for interactive deployment from the channel.
To set up a Slack integration, you need to have permission to create a Slack app.

<img src="https://user-images.githubusercontent.com/1632478/105636936-023ffb00-5eae-11eb-8574-7eb217b29812.png" width="80%">

## Integration

1. Create a new Slack app in scratch mode.
    * https://api.slack.com/apps
2. Change the settings of the application as follows.
    * Features - Interactivity & Shortcuts
        * Turn on the `Interactivity` toggle.
        * `Requests URL`: `https://{CONSOLE_URL}/api/v2/slack/post`
        * Press `Save changes`
    * Features - OAuth & Permissions
        * Redirect URLs
            * Press `Add New Redirect URL`
                * `Redirect URLs`: `https://{CONSOLE_URL}/api/v2/slack/auth`
                * Press `Add` and `Save URLs`
        * Scopes
            * Bot Token Scopes
                * Press `Add an OAuth Scope` to add `app_mentions:read`, `chat:write`, `users:read`. 
　　　　 * OAuth Tokens for Your Workspace
            * Press `Install to Workspace`.
    * Features - App Home (Optional)
        * Your App’s Presence in Slack
            * Turn on the `Always Show My Bot as Online` toggle.
3. Launch Slack and add the app you just created to the channel where you want to register the bot.
4. Open `config/settings.local.yml` and add the following parameters.
    * `slack.signing_secret`: Specify the `Signing Secret` that will be displayed on the `Basic Information` page.
    * `slack.api_token`: Specify the `Bot User OAuth Token` that will be displayed on the `OAuth & Permissions` page.
    * `slack.vertification_token`: Specify the `Verification Token` that will be displayed on the `Basic Information` page.
    * `slack.client_id`: Specify the `Client ID` that will be displayed on the `Basic Information` page.
    * `slack.client_secret`: Specify the `Client Secret` that will be displayed on the `Basic Information` page.
    * `slack.channel`: Name of the Slack channel where you added the bot.

5. Restart genova for the configuration to take effect.
    ```shell
    $ docker-compose stop && docker-compose up -d
    ```
6. Open the Slack app screen again and make the following settings.
    * Settings - Manage Distribution
        * Share Your App with Your Workspace
            * Press `Add to Slack`.
            * JSON with `team_id` will be returned if the integration with Slack is successful
    * Features - Event Subscriptions
        * Turn on the `Enable Events` toggle.
        * `Requests URL`: `https://{CONSOLE_URL}/api/v2/slack/event`
        * Press `Subscribe to bot events`.
            * Press `Add Bot User Event` and add `app_mention`.
            * Press `Save changes`
7. The setup is now complete.
Open Slack, and in the channel where the Bot is running, type `@{BOT} help`.
If you see a help message, you have succeeded.

## Restrict deploying users

Permissions can be used to limit the members that can be deployed from a channel.
If a member who does not own the permission tries to deploy, an insufficient access permission error will occur.

```yaml
# config/settings.local.yml
slack:
  permissions:
    # Target of restrictions. You can specify `repository` or `cluster` or 'workflow'.
    - policy: cluster

      # You can specify full match or partial match for string (e.g. `production-*`, `*`).
      # If only asterisks are specified, they must be enclosed in single quotes.
      # * When `policy` is a `repository`: Target repository name.
      # * When `policy` is a `cluster`: Target cluster name.
      # * When `policy` is a `workflow`: Target workflow name.
      resources:
        - production-api

      # List of allowed users. User can be specified by Slack user ID.
      allow_users:
        - U04F0AWUE
```

* If you add the `permission` parameter, the default behavior is to refuse to deploy all members.

