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
LambdaRole and click on Create policy4. Click  on the Roles

Click  on the Roles

5. Select AWS Service as the trusted entity type

Select AWS Service as the trusted entity type

6. Search for the LambdaRole we had created and click Next

Search for the LambdaRole we had created and click Next

7. Provide the name as AWSlambdaRole and click on Create Role

Provide the name as AWSlambdaRole and click on Create Role

8. AWSLambdaRole is created successfully.

AWSLambdaRole is created successfully.

3. Configure the Lambda Function 
We are going to create a Lambda Function in this section

1. Search for Lambda and Click on Create a function.

Search for Lambda and Click on Create a function.

2. Select the Author from scratch Name as LambdaAutomation and Select the Runtime as Python 3.9.

Select the Author from scratch Name as LambdaAutomation 

4.   select the Use an existing role choose the role we created and then click on Create Function.

Create Function

Here, we have successfully created the Lambda Function.

successfully created the Lambda Function.

Under Code, replace the existing code with the below Python code and click on deploy to save it



import boto3

region = 'us-west-1'

instances = ['i-12345cb6de4f78g9h']

ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):

ec2.stop_instances(InstanceIds=instances)

print('stopped your instances: ' + str(instances))
 we have successfully deployed the Python code in the Lambda Function.

 4. Configure the EventBridge
We are going to create an EventBridge and add a trigger

1. Navigate to  Lambda Console and click on Add Trigger.

Add Trigger.

2. Select the EventBridge (CloudWatch Events)

EventBridge (CloudWatch Events)

3. Select Create a new rule and Select the Rule type as Schedule expression.

Select Create a new rule and Select the Rule type as Schedule expression.

4. Now in the New Google Tab, search for the UTC Time Right Now.

UTC Time Right Now.

5. we will write the Expression as cron(47 6 ? * * *) for  the instance to be stopped after 10 minutes

cron(47 6 ? * * *) for  the instance to be stopped after 10 minutes

6. We have successfully added the Trigger.

successfully added the Trigger.

5. Verify the Lambda Function & EventBridge Rule
We are going to verify the instance state in this section

1. Now it’s 6:47 UTC, refresh the EC2 Console and you can our EC2 Instance has Stopped Automatically.

EC2 Instance has Stopped Automatically

Thus we have successfully automated the process of Stopping the AWS EC2 Instance at the Specific Time