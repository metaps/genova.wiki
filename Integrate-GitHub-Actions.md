genova supports continuous delivery in conjunction with GitHub Actions.

Simply create the following workflow in GitHub Actions to enable deployment triggered by a push to GitHub.

```yaml
name: deploy
on: push
jobs:
  deploy:
    runs-on: ubuntu-18.04
    steps:
      - uses: actions/checkout@v1
      - uses: fjogeleit/http-request-action@master
        with:
          url: https://***/api/v2/github/actions/push
          method: POST
          customHeaders: >-
            {
              "X-GITHUB-SECRET-KEY": "${{secrets.GENOVA_GITHUB_SECRET_KEY}}"
            }
          data: >-
            {
              "account": "${{github.event.repository.owner.name}}",
              "repository": "${{github.event.repository.name}}",
              "ref": "${{github.event.ref}}",
              "commit_url": "${{github.event.head_commit.url}}",
              "author": "${{github.event.head_commit.author.username}}",
              "pushed_at": "${{ github.event.repository.pushed_at }} "
            }

```

* `X-GITHUB-SECRET-KEY` specifies the authentication key for sending requests from GitHub to genova. The string can be composed of any alphanumeric characters. The created string should also be registered to `github.secret_key` in the `config/settings.local.yml` file.
* The cluster and service to be deployed to can be set with the [`auto_deploy`](https://github.com/metaps/genova/wiki/Deploy-configuration#auto-deploy) parameter.
