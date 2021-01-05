The Platform Authorizer can be integrated into frameworks, in addition to standalone deployment.

- Usage guidance for SAM ([Serverless Application Model][]) can be found [here](https://github.com/Cimpress-MCP/Platform-Authorizer/wiki/How-To-Use-It-with-SAM-(Serverless-Application-Model)).
- Usage guidance for the [Serverless][] framework can be found [here](https://github.com/Cimpress-MCP/Platform-Authorizer/wiki/How-To-Use-It-with-Serverless).

[Serverless Application Model]: https://github.com/awslabs/serverless-application-model
[Serverless]: https://serverless.com

Those links and more can also be found on the sidebar.

## IAM Configuration

Irrespective of deployment method, the role performing deployment will require a policy (inline or otherwise) with at least the following permissions:

```json
{
  "Effect": "Allow",
  "Action": [
    "serverlessrepo:CreateCloudformationChangeSet",
    "serverlessrepo:CreateCloudformationTemplate"
  ],
  "Resource": "arn:aws:serverlessrepo:us-east-1:820870426321:applications/platform-authorizer"
}
```

As of 2021-01-05, there is no AWS managed policy which fits the bill.
