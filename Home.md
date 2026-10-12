Welcome to the Jyoti-DevOps wiki!
Automate Start/Stop AWS EC2 Instance Using Lambda: Step-by-Step Guide
We’re going to follow the steps below:

Creating an AWS EC2 Instance
Setting up an AWS IAM Role
Configuring a Lambda Function
Configuring EventBridge
Verifying the Lambda Function & EventBridge Rule.
1. Creating an AWS EC2 Instance
Refer to this blog to create an AWS [EC2 Instance](https://k21academy.com/amazon-web-services/linux-ec2-instance/)

2. Create an AWS IAM Role
<img width="485" height="172" alt="image" src="https://github.com/user-attachments/assets/25db524c-6d0d-47f4-aa98-212627fd0243" />

We are going to  Create an IAM role Policy.

1. Click on the Policies from the Left Side and click on Create Policy.

create policy

2. Replace the existing Policy with the below policy.

<img width="482" height="301" alt="image" src="https://github.com/user-attachments/assets/4386baa4-a4f7-4f8e-9e91-96bd2d2b4516" />


existing Policy

{  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Start*",	
        "ec2:Stop*"
      ],
      "Resource": "*"
    }
  ]
}
3. Policy Name as LambdaRole and click on Create policy
<img width="486" height="116" alt="image" src="https://github.com/user-attachments/assets/b2261113-2a45-4990-b7f1-287ca3daeb9e" />

LambdaRole and click on Create policy4. Click  on the Roles

Click  on the Roles
<img width="476" height="167" alt="image" src="https://github.com/user-attachments/assets/5e3ebd02-7e16-4ec9-9853-56a6c0da24ba" />


5. Select AWS Service as the trusted entity type
<img width="474" height="221" alt="image" src="https://github.com/user-attachments/assets/bb68e917-1477-4530-b21e-a6b61f0639e2" />


Select AWS Service as the trusted entity type

6. Search for the LambdaRole we had created and click Next
<img width="444" height="197" alt="image" src="https://github.com/user-attachments/assets/bf1f6bc2-a3f6-4e77-8d22-9983842a066f" />


Search for the LambdaRole we had created and click Next

7. Provide the name as AWSlambdaRole and click on Create Role
<img width="460" height="179" alt="image" src="https://github.com/user-attachments/assets/e5ef55c5-162b-4de0-8365-084baf5be671" />


Provide the name as AWSlambdaRole and click on Create Role

8. AWSLambdaRole is created successfully.
<img width="465" height="136" alt="image" src="https://github.com/user-attachments/assets/c8588fa5-36b6-4d56-9f0c-bd3edd7c59b3" />


AWSLambdaRole is created successfully.

3. Configure the Lambda Function 
<img width="505" height="145" alt="image" src="https://github.com/user-attachments/assets/68bcd7bb-08b5-47f6-92a6-6efb15d550f0" />

We are going to create a Lambda Function in this section

1. Search for Lambda and Click on Create a function.

Search for Lambda and Click on Create a function.

2. Select the Author from scratch Name as LambdaAutomation and Select the Runtime as Python 3.9.
<img width="485" height="162" alt="image" src="https://github.com/user-attachments/assets/675b7f1f-aba5-47d5-9260-980b1e3c19b4" />


Select the Author from scratch Name as LambdaAutomation 

4.   select the Use an existing role choose the role we created and then click on Create Function.
<img width="483" height="161" alt="image" src="https://github.com/user-attachments/assets/dbb99cbd-9022-4395-a2f2-27b1a23f5309" />


Create Function

Here, we have successfully created the Lambda Function.
<img width="488" height="194" alt="image" src="https://github.com/user-attachments/assets/b1b02bfd-183f-4652-ad97-5e3407abf5e5" />


successfully created the Lambda Function.

Under Code, replace the existing code with the below Python code and click on deploy to save it
<img width="476" height="200" alt="image" src="https://github.com/user-attachments/assets/8d7f3531-ff2f-4ae9-b5dd-b9822048c7d2" />



import boto3

region = "us-east-1"
instances = ["i-043419e336a4165dd"]

ec2 = boto3.client("ec2", region_name=region)

def lambda_handler(event, context):
    print("Lambda function triggered")
    print("Event received:", event)

    response = ec2.stop_instances(
        InstanceIds=instances
    )

    print("Stop request response:", response)

    return {
        "statusCode": 200,
        "body": "EC2 stop request submitted"
    }
 we have successfully deployed the Python code in the Lambda Function.

 4. Configure the EventBridge
We are going to create an EventBridge and add a trigger

1. Navigate to  Lambda Console and click on Add Trigger.
<img width="490" height="184" alt="image" src="https://github.com/user-attachments/assets/b860d04f-1a48-4ea2-979c-199e50a94b96" />


Add Trigger.

2. Select the EventBridge (CloudWatch Events)
<img width="483" height="298" alt="image" src="https://github.com/user-attachments/assets/3c903ff2-0dfa-4e1a-8edf-da84d3519817" />


EventBridge (CloudWatch Events)

3. Select Create a new rule and Select the Rule type as Schedule expression.
<img width="486" height="269" alt="image" src="https://github.com/user-attachments/assets/66e13e41-a6ee-42cf-8e67-ed971c9e4381" />


Select Create a new rule and Select the Rule type as Schedule expression.

4. Now in the New Google Tab, search for the UTC Time Right Now.
<img width="488" height="224" alt="image" src="https://github.com/user-attachments/assets/e0b8c6cf-fc83-432a-bc24-0f297869346a" />


UTC Time Right Now.

5. we will write the Expression as cron(47 6 ? * * *) for  the instance to be stopped after 10 minutes
<img width="482" height="207" alt="image" src="https://github.com/user-attachments/assets/86d6831a-f80d-4a1c-b58c-e43de4128538" />


cron(47 6 ? * * *) for  the instance to be stopped after 10 minutes

6. We have successfully added the Trigger.
<img width="485" height="218" alt="image" src="https://github.com/user-attachments/assets/63fd94b4-a1a0-4699-95d5-842f8011ef7d" />


successfully added the Trigger.

5. Verify the Lambda Function & EventBridge Rule
We are going to verify the instance state in this section

1. Now it’s 6:47 UTC, refresh the EC2 Console and you can our EC2 Instance has Stopped Automatically.
<img width="488" height="99" alt="image" src="https://github.com/user-attachments/assets/27a79470-fb0f-4c78-a065-d43362a3dffa" />


EC2 Instance has Stopped Automatically

Thus we have successfully automated the process of Stopping the AWS EC2 Instance at the Specific Time