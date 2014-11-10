security_monkey
-------------------------

The current security_monkey docker images are **not production ready**.  This guide will help you get up and running quickly, but take note of the following:

* The docker images ship with a self-signed certificate and private key.  You will want to replace these with a trusted certificate.
* SES / SMTP are not enabled currently in these docker images.  You may not receive e-mails.
* Ensure the docker host has the correct time.  Communication with the AWS API's require the container to be within 15 minutes of actual.
* The docker images currently do not export logs off the container.

## Create IAM Role (name it SecurityMonkey)

In the AWS Console, setup an IAM Role named __SecurityMonkey__.  This role should have read-only permissions to the items security_monkey will monitor:

![Create SecurityMonkey IAM Role.](http://securitymonkey.readthedocs.org/en/latest/_images/resized_name_securitymonkey_role.png)

Select “Amazon EC2” under “AWS Service Roles”.

![Select “Amazon EC2” under “AWS Service Roles”.](http://securitymonkey.readthedocs.org/en/latest/_images/resized_create_role.png)

Select “Custom Policy”:

![Select "Custom Policy"](http://securitymonkey.readthedocs.org/en/latest/_images/resized_role_policy.png)

Paste in this JSON with the name "SecurityMonkeyReadOnly":

IAM ROLE POLICY:

    {
      "Statement": [
        {
          "Action": [
            "cloudwatch:Describe*",
            "cloudwatch:Get*",
            "cloudwatch:List*",
            "ec2:Describe*",
            "elasticloadbalancing:Describe*",
            "iam:List*",
            "iam:Get*",
            "route53:Get*",
            "route53:List*",
            "rds:Describe*",
            "s3:GetBucketAcl",
            "s3:GetBucketCORS",
            "s3:GetBucketLocation",
            "s3:GetBucketLogging",
            "s3:GetBucketPolicy",
            "s3:GetBucketVersioning",
            "s3:GetLifecycleConfiguration",
            "s3:ListAllMyBuckets",
            "sdb:GetAttributes",
            "sdb:List*",
            "sdb:Select*",
            "ses:Get*",
            "ses:List*",
            "sns:Get*",
            "sns:List*",
            "sqs:GetQueueAttributes",
            "sqs:ListQueues",
            "sqs:ReceiveMessage"
          ],
          "Effect": "Allow",
          "Resource": "*"
        }
      ]
    }

## Create an IAM User (name it security_monkey_docker_user)

In the AWS Console, setup an IAM User named security_monkey_docker_user.  This IAM User needs to have the ability to perform an assume_role to the IAM Role you just created.

![Create an IAM User named security_monkey_docker_user with access keys.](http://i.imgur.com/abPtToX.png)

Save the access key and secret key to boto.cfg
![Save the access key and secret key to boto.cfg](http://i.imgur.com/4qlKPnC.png)

This file will be passed into the docker instances later.

    [Credentials]
    aws_access_key_id = <YOUR_ACCESS_KEY>
    aws_secret_access_key = <YOUR_SECRET_KEY>

Attach a User Policy to the IAM User:
![Attach a User Policy to the IAM User.](http://i.imgur.com/ohnFKZ5.png)

Select Custom Policy:
![Select Custom Policy.](http://i.imgur.com/jHf8lmd.png)

Replace the ARN below with the ARN for the IAM Role you created (arn:aws:iam::< YOUR_ACCOUNT_ID >:role/SecurityMonkey)

IAM USER POLICY:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "Stmt1415584016000",
          "Effect": "Allow",
          "Action": [
            "sts:AssumeRole"
          ],
          "Resource": [
            "arn:aws:iam::<YOUR_ACCOUNT_ID>:role/SecurityMonkey"
          ]
        }
      ]
    }

![](http://i.imgur.com/kxF9IYX.png)

### Setup a Trust Relationship from the IAM User to the IAM Role

From the SecurityMonkey IAM Role you previously setup, create a trust relationship so that the IAM Role allows assume_role from the IAM User:

![Add Trust Relationship](http://i.imgur.com/kYGhuZc.png)

IAM ROLE TRUST RELATIONSHIP:

    {
      "Version": "2008-10-17",
      "Statement": [
        {
          "Sid": "",
          "Effect": "Allow",
          "Principal": {
            "AWS": [
              "arn:aws:iam::<YOUR_ACCOUNT_ID>:user/security_monkey_docker_user"
            ]
          },
          "Action": "sts:AssumeRole"
        }
      ]
    }

![Setup Trust Relationship to allow the IAM User to assume to the IAM Role.](http://i.imgur.com/695VyIM.png)

## Run all the dockers:

Run Postgres:

    docker run -d --name security_monkey-postgres postgres:9.3.5

Init the DB:

    docker run -i -t --name security_monkey-apiinit --link security_monkey-postgres:postgres netflixoss/security_monkey-apiinit:latest

Make sure the boto.cfg file (created earlier) is in the current folder before proceeding.

Run the API:

    docker run -i -d --name security_monkey-api --link security_monkey-postgres:postgres -v `pwd`/boto.cfg:/etc/boto.cfg:ro netflixoss/security_monkey-api:latest

Run Nginx:

    docker run -i -d --name security_monkey-nginx --link security_monkey-api:smapi netflixoss/security_monkey-nginx:latest

Determine the IP address of the security_monkey-nginx container.  You will need this for the browser in the next step.

    docker ps -q | xargs docker inspect --format '{{ .NetworkSettings.IPAddress }}  {{ .Name }} {{ .Config.Image }} {{ .State.Running }} {{ .Id }}'

Bring up the website and create a user account.

    https://SECURITY_MONKEY_NGINX/register

![Register a new user account.](http://i.imgur.com/PAIYRcP.png)

Once you have created an account, navigate to the settings page to create a new AWS account:

    https://SECURITY_MONKEY_NGINX/#/createaccount

![Create a new AWS account in Security Monkey](http://i.imgur.com/IXjVuJo.png)

After an AWS account has been created, run the scheduler

    docker run -i -d --name security_monkey-scheduler --link security_monkey-postgres:postgres -v `pwd`/boto.cfg:/etc/boto.cfg:ro netflixoss/security_monkey-scheduler:latest

In a few minutes, you should start seeing results in the web UI:

    https://SECURITY_MONKEY_NGINX/#/

You can set the AutoRefresh so the website checks for updates every 30 seconds.

![Set AutoRefresh to True when waiting for a change to appear in security_monkey.](http://i.imgur.com/5LncUWH.png)