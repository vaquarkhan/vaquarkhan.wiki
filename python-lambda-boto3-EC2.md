     import os
     import boto3

    AMI = os.environ['AMI']
    INSTANCE_TYPE = os.environ['INSTANCE_TYPE']
    KEY_NAME = os.environ['KEY_NAME']
    SUBNET_ID = os.environ['SUBNET_ID']

           ec2 = boto3.resource('ec2')


          def lambda_handler(event, context):

            instance = ec2.create_instances(
            ImageId=AMI,
            InstanceType=INSTANCE_TYPE,
            KeyName=KEY_NAME,
            SubnetId=SUBNET_ID,
            MaxCount=1,
            MinCount=1
          )

          print("New instance created:", instance[0].id)


--------------------
## Execution policy

     {
        "Version": "2012-10-17",
          "Statement": [{
            "Effect": "Allow",
            "Action": [
              "logs:CreateLogGroup",
              "logs:CreateLogStream",
              "logs:PutLogEvents"
             ],
            "Resource": "arn:aws:logs:*:*:*"
           },
          {
           "Action": [
            "ec2:RunInstances"
              ],
            "Effect": "Allow",
            "Resource": "*"
           }
         ]
       }


### Env variable

AMI=ami-0b898040803850657
INSTANCE_TYPE=t2.micro
KEY_NAME=ec2
SUBNET_ID=subnet-01eb9a0bc055ee34e


Note: Begin by creating an EC2 key pair and saving it locally.

Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.

In the navigation pane, under NETWORK & SECURITY, choose Key Pairs. Note: The navigation pane is on the left side of the Amazon EC2 console. If you do not see the pane, it might be minimized; choose the arrow to expand the pane.

Choose Create Key Pair.

Enter a name for the new key pair in the Key pair name field of the Create Key Pair dialog box, and then choose Create.

The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is .pem. Save the private key file in a safe place. Important: This is the only chance for you to save the private key file. You'll need to provide the name of your key pair when you launch an instance and the corresponding private key each time you connect to the instance.

If you will use an SSH client on a Mac or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

chmod 400 my-key-pair.pem
If you do not set these permissions, you cannot connect to your instance using this key pair.

check_circle