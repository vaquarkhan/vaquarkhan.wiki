Both the ID token and access token will expire after one hour. To use them after that you'll need the refresh token to refresh the access/id tokens for another hour. The refresh token expires after 30 days.Jun 15, 2018


1. Auth tokens expire after an hour.
2. A new auth token may be requested upon the issuance of a refresh token.
3. After 1 to 30 days, Cognito will not issue a refresh token - the number of days is configured per app, in the App Client Settings.



- https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html


				fetch("https://cognito-idp.<cognito-user-pool-region>.amazonaws.com/", {
					headers: {
						"X-Amz-Target": "AWSCognitoIdentityProviderService.InitiateAuth",
						"Content-Type": "application/x-amz-json-1.1",
					},
					mode: 'cors',
					cache: 'no-cache',
					method: 'POST',
					body: JSON.stringify({
						ClientId: "<cognito-user-pool-client-id>",
						AuthFlow: 'REFRESH_TOKEN_AUTH',
						AuthParameters: {
							REFRESH_TOKEN: "<cognito-refresh-toke>",
							//SECRET_HASH: "your_secret", // In case you have configured client secret
						}
					}),
				}).then((res) => {
					return res.json(); // this will give jwt id and access tokens
				});




When using Authentication with AWS Amplify, you don’t need to refresh Amazon Cognito tokens manually. The tokens are automatically refreshed by the library when necessary.
- https://github.com/vaquarkhan/messaga