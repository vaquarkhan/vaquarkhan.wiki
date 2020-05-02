# Export using CLI

# Export as Text Table

aws --region XXXXXXXXX cognito-idp list-users --user-pool-id XXXXXXXXXXXXX --output table > ~/users.txt

# Export as JSON

aws --region XXXXXXXXX cognito-idp list-users --user-pool-id XXXXXXXXXXXXX --output json > ~/users.json

# Export User Pool with more than 60 users (pagination)

aws --region XXXXXXXXX cognito-idp list-users --user-pool-id XXXXXXXXXXXXX --pagination-token INCREDIBLYLONGSTRINGHERE --output json > ~/users-2.json


#Lambda Trigger

create  User Migration trigger . it executes a Lambda function whenever a user isn’t found in the User Pool during login (or password recovery). The Lambda function must return if the user is legit, and if so, Cognito will automatically create the user in the new User Pool.

- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-import-using-lambda.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-migrate-user.html#cognito-user-pools-lambda-trigger-syntax-user-migration
- https://medium.com/collaborne-engineering/migrate-aws-cognito-user-pools-ff2a91a745a2
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-import-using-lambda.html