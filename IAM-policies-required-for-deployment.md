The IAM policies required by genova are as follows.

* As of March 29, 2024, specifying the `ecs:TagResource` action is now mandatory for IAM roles required by genova. Without the action, an error `because no identity-based policy allows the ecs:TagResource action` will occur. See [Tagging Authorization](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-account-settings.html) for more information.

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:BatchCheckLayerAvailability",
                "ecr:CompleteLayerUpload",
                "ecr:CreateRepository",
                "ecr:DescribeRepositories",
                "ecr:GetAuthorizationToken",
                "ecr:InitiateLayerUpload",
                "ecr:PutImage",
                "ecr:UploadLayerPart",
                "ecs:DescribeClusters",
                "ecs:DescribeServices",
                "ecs:DescribeTaskDefinition",
                "ecs:DescribeTasks",
                "ecs:ListTasks",
                "ecs:RegisterTaskDefinition",
                "ecs:RunTask",
                "ecs:TagResource",
                "ecs:UpdateService",
                "events:ListRules",
                "events:ListTargetsByRule",
                "events:PutRule",
                "events:PutTargets",
                "iam:GetRole",
                "iam:PassRole"
            ],
            "Resource": "*"
        }
    ]
}
```

If you are going to encrypt or composite using KMS for environment variables, or retrieve secret values using the Parameter Store or Secrets Manager, you will also need the following IAM policies.

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt",
                "kms:Encrypt",
                "ssm:GetParameter",
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "(KMS_KEY_ARN)"
        }
    ]
}
```