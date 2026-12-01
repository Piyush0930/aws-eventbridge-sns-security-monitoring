# AWS Security Monitoring & Alerting

## Overview

This project documents an AWS security monitoring and alerting setup using AWS CloudTrail, Amazon EventBridge, Amazon SNS, and a restricted Canary IAM user.

The objective is to detect selected AWS API activities and unauthorized operation attempts and send email notifications for monitoring and security awareness.

## Architecture

```text
AWS User / IAM User
        |
        | AWS API Activity
        v
   AWS CloudTrail
        |
        | Events
        v
 Amazon EventBridge
        |
        | Event Pattern Matching
        v
    Amazon SNS
        |
        | Notification
        v
  Email Notification
```

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS CloudTrail | Records AWS API activity |
| Amazon EventBridge | Filters events based on defined rules |
| Amazon SNS | Delivers notifications |
| AWS IAM | Manages identities and permissions |
| Canary IAM User | Used for testing unauthorized operations and alerting |

## 1. AWS Activity Monitoring

EventBridge rules are configured to detect selected API activities from AWS services such as:

- AWS Systems Manager (SSM)
- AWS Lambda
- AWS Identity and Access Management (IAM)

### Monitored Activities

| AWS Service | API Activity | Purpose |
|---|---|---|
| SSM | `SendCommand` | Detect command execution requests |
| SSM | `StartSession` | Detect Session Manager access |
| IAM | `CreateAccessKey` | Detect access key creation |
| Lambda | `UpdateFunctionCode` | Detect Lambda code modifications |

### EventBridge Event Pattern

```json
{
  "source": [
    "aws.ssm",
    "aws.lambda",
    "aws.iam"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "ssm.amazonaws.com",
      "lambda.amazonaws.com",
      "iam.amazonaws.com"
    ],
    "eventName": [
      "SendCommand",
      "StartSession",
      "CreateAccessKey",
      "UpdateFunctionCode20150331v2",
      "UpdateFunctionCode"
    ]
  }
}
```

The rule filters CloudTrail events based on the specified service sources and API operation names.

When a matching event is detected, EventBridge sends it to the configured SNS topic.

## 2. Canary IAM User Monitoring

A restricted IAM user is used to test security alerting for unauthorized or restricted API operations.

The Canary user has no permissions to perform the monitored actions.

### Test Scenarios

| Test | API Operation | Objective |
|---|---|---|
| EC2 instance launch attempt | `RunInstances` | Test unauthorized resource creation alert |
| EC2 instance modification attempt | `ModifyInstanceAttribute` | Test unauthorized instance modification alert |

### Monitoring Flow

```text
Canary IAM User
        |
        | Unauthorized API Request
        v
   AWS CloudTrail
        |
        v
 Amazon EventBridge
        |
        v
    Amazon SNS
        |
        v
 Email Alert
```

The purpose is to validate whether restricted API activity can be detected and whether the notification workflow functions as expected.

> Note: The exact Canary rule event pattern and target configuration should be verified in the AWS console before treating these scenarios as confirmed monitoring capabilities.

## 3. Notification Workflow

The notification process follows these steps:

1. An AWS API operation is performed.
2. CloudTrail records the API activity.
3. EventBridge evaluates the event against configured rules.
4. A matching rule triggers its configured SNS target.
5. SNS delivers the notification to subscribed email addresses.

## 4. AWS Console Verification

### CloudTrail

Navigate to:

`AWS Console → CloudTrail → Event history`

Verify API activity, event name, user identity, and whether the request was successful or denied.

### EventBridge

Navigate to:

`AWS Console → Amazon EventBridge → Event buses → Default → Rules`

Verify:

- Rule status
- Event pattern
- Target configuration
- SNS topic mapping

### SNS

Navigate to:

`AWS Console → Amazon SNS → Topics`

Verify:

- Topic configuration
- Email subscriptions
- Subscription confirmation status

## 5. Security Considerations

- Use least-privilege IAM permissions.
- Avoid using production credentials for testing.
- Do not expose AWS account IDs, client names, credentials, access keys, or sensitive configuration in public repositories.
- Test monitoring rules in a controlled environment.
- Verify EventBridge targets and SNS subscriptions.
- Review CloudTrail records to confirm whether the activity was captured.

## 6. Project Objectives

- Understand AWS API activity monitoring.
- Implement event-based alerting.
- Learn CloudTrail and EventBridge integration.
- Configure SNS email notifications.
- Test security monitoring using a restricted IAM identity.
- Understand how AWS security events can be detected and notified.

## Disclaimer

This repository contains documentation of an AWS monitoring approach. Actual event coverage depends on the deployed EventBridge event patterns, CloudTrail configuration, and target integrations.

Some examples may require additional event rules to be configured before they generate notifications.

---

**Technologies:** AWS CloudTrail · Amazon EventBridge · Amazon SNS · AWS IAM · AWS Security
