## 🌩️EC2 Instance Launch with Enforced Tagging Policy Using AWS

#### 🎯Project Overview

This project demonstrates how to enforce tagging standards for AWS EC2 instances using **AWS Tag Policies**. Proper tagging ensures:

Standardization across the organization

Cost allocation and management

Resource identification and accountability

In this project, interns will configure a tag policy, launch EC2 instances with mandatory tags, and observe the behavior when required tags are missing.

---

 #### Objectives

By completing this project, the intern will be able to:

1.Understand AWS tagging best practices.

2.Configure and verify tag policy enforcement.

3.Launch EC2 instances through the AWS Console or CLI only when mandatory tags are provided.

4.Demonstrate how the absence of required tags prevents instance creation.

---

#### Prerequisites

AWS account with **AWS Organizations** enabled (for Tag Policies)

Administrator or sufficient IAM permissions to manage:

Tag Policies

EC2 Instances

(Optional) Service Control Policies (SCPs)

Basic knowledge of AWS EC2 instances

AWS CLI installed (optional, for CLI-based testing)

---

#### Required Tags

The following tags are mandatory for all EC2 instances:

| Tag Key | Tag Value Example                             | Purpose                          |
| ------- | --------------------------------------------- | -------------------------------- |
| Name    | Rahul                                         | Identifies the instance owner    |
| emailID | [rahul@example.com](mailto:rahul@example.com) | Contact for accountability       |
| phoneNo | 9876543210                                    | Contact for urgent notifications |
| Place   | Pune                                          | Resource grouping by location    |

Note: Tag values can be customized per intern or user.

---

#### Step 1: Implement Tag Policy

##### Option 1: Using AWS Tag Policies

1.Navigate to AWS Organizations → Policies → Tag Policies.

2.Click Create Policy.

3.Add the following JSON policy:

```json
{
  "tags": {
    "Name": {
      "enforced_for": ["ec2:Instance"]
    },
    "emailID": {
      "enforced_for": ["ec2:Instance"]
    },
    "phoneNo": {
      "enforced_for": ["ec2:Instance"]
    },
    "Place": {
      "enforced_for": ["ec2:Instance"]
    }
  }
}

```

4.Attach the policy to the Organizational Unit (OU) containing your AWS account.

5.This ensures EC2 instances cannot be launched without the required tags.

--- 

##### Option 2: Using IAM Policy (Alternative).

If Tag Policies are unavailable, enforce tags via an IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyEC2WithoutTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestTag/Name": "Rahul",
          "aws:RequestTag/emailID": "rahul@example.com",
          "aws:RequestTag/phoneNo": "9876543210",
          "aws:RequestTag/Place": "Pune"
        }
      }
    }
  ]
}

```

---

#### Step 2: Launch EC2 Instance with Required Tags

##### Using AWS Console

1.Go to EC2 → Launch Instance.

2.Select an AMI, instance type, and other configurations.

3.In Tags, add the required tags:

Using AWS CLI

```bash
aws ec2 run-instances \
    --image-id ami-xxxxxxxxxxxx \
    --count 1 \
    --instance-type t2.micro \
    --key-name MyKeyPair \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Rahul},{Key=emailID,Value=rahul@example.com},{Key=phoneNo,Value=9876543210},{Key=Place,Value=Pune}]'

```

---


#### Step 3: Attempt EC2 Launch Without Tags

1.Try launching another EC2 instance without adding the required tags.

2.Observe the behavior:

   Console: Error message like Tag policy violation: Required tags missing.

   CLI: AccessDenied or similar rejection message.

   Screenshot/Error capture is recommended for documentation.


---


#### Step 4: Verification and Documentation

1.Ensure instances with all required tags launch successfully.

2.Confirm instances without tags are blocked.

3.Document the process with:

      Screenshots of successful and failed launches

       JSON of Tag Policy / IAM Policy

       Explanation of enforcement behavior and reasoning

---


#### Optional Advanced Testing

Apply Service Control Policies (SCPs) to the OU to simulate tag enforcement at a higher level.

Use AWS Config to track non-compliant resources post-launch.

---

#### References

    AWS Tagging Best Practices
    AWS Organization - Tag Polices
    AWS EC2 Launch Instances
