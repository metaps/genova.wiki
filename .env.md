.env file, please define environment variables.

| Environment name | Default | Required | Description |
| --- |----| --- | ---|
| GITHUB_PEM | ~/ssh/id_rsa | Yes | GitHus secret key. Key must be registered in `Deploy Keys` of GitHub.　|
| SECRET_KEY_BASE | | Yes | Rails secret key. |
| AWS_ACCOUNT_ID | | Yes | |
| AWS_REGION | ap-northeast-1 | Yes | |
| AWS_ACCESS_KEY | | No| Not recommended (*1) |
| AWS_SECRET_KEY | | No | Not recommended (*1) |
| GITHUB_SECRET_KEY | | No (*2) | Push used in request source authentication signature at deployment. |
| RAILS_ENV| development | Yes | |
| RAILS_SERVE_STATIC_FILES | true | Yes | |
| REDIS_HOST | redis | Yes | |
| REDIS_PORT | 6379 | Yes | |
| REDIS_DB | 0 | Yes | |
| SLACK_CLIENT_ID | | No (*3) | |
| SLACK_CLIENT_SECRET | | No (*3) | |
| SLACK_API_TOKEN | | No (*3) | |
| SLACK_VERIFICATION_TOKEN | | No (*3) | |
| SLACK_CHANNEL | | No (*3) | Slack notification channel |
| GENOVA_URL | http://localhost:3000 | Yes | Console URL |
| MONGO_HOST | mongo | Yes ||
| MONGO_PORT | 27017 | Yes | |
| MONGO_DB | bot-server_development | Yes | |
| MONGO_DB_TEST | bot-server_test | Yes | |

* ※1: Attach following policy to user or instance.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:DescribeLoadBalancers",
                "iam:GetRole",
                "iam:PassRole",
                "kms:*",
                "ecs:*",
                "elasticloadbalancing:DescribeTargetGroups",
                "ecr:*",
                "events:*"
            ],
            "Resource": "*"
        }
    ]
}
```
* ※2: Required if using GitHub deployment. 
* ※3: Required if using Slack deployment. Value can be checked with slack app console.
