
		=================================
		IN Dev account-111111111111:

		On Role: arn:aws:iam::111111111111:role/service-role/biops-lambda-role
		Trust Relationship:

		{
			"Version": "2012-10-17",
			"Statement": [
				{
					"Effect": "Allow",
					"Principal": {
						"Service": "lambda.amazonaws.com"
					},
					"Action": "sts:AssumeRole"
				}
			]
		}


		Inline Policy:

		{
			"Version": "2012-10-17",
			"Statement": [
				{
					"Sid": "VisualEditor0",
					"Effect": "Allow",
					"Action": "sts:AssumeRole",
					"Resource": "arn:aws:iam::222222222222:role/qs-admin-target"
				}
			]
		}

		=======================



		IN Prod account-222222222222:
		For Role: arn:aws:iam::222222222222:role/qs-admin-target
		Trust Relationship

		{
			"Version": "2012-10-17",
			"Statement": [
				{
					"Effect": "Allow",
					"Principal": {
						"AWS": [
							"arn:aws:iam::111111111111:root",
							"arn:aws:iam::111111111111:role/service-role/biops-lambda-role"
						]
					},
					"Action": "sts:AssumeRole",
					"Condition": {}
				}
			]
		}

		============


- https://aws.amazon.com/premiumsupport/knowledge-center/lambda-function-assume-iam-role/
- https://tomgregory.com/jenkins-assume-role-in-another-aws-account/
- https://www.youtube.com/watch?v=Ob1zYHjqNwo