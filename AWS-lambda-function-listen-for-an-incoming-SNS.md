				let response;

				const mssql = require("mssql");
				const AWS = require("aws-sdk");
				const uuidv4 = require("uuid/v4");

				exports.handler = async (event, context) => {

					//console.log(JSON.stringify(event));
					var secret;
					var snsMessage = JSON.parse(event.Records[0].Sns.Message);
					console.log("getting secret");
					try {
						var data = await new AWS.SecretsManager().getSecretValue({ SecretId: process.env.DATABASE }).promise();
							console.log("got data");
						if ('SecretString' in data) {
							secret = data.SecretString;
							secret = JSON.parse(secret);
						}
						else {
							let buff = new Buffer(data.SecretBinary, 'base64');
							secret = buff.toString('ascii');
						}

						const config = {
							user: secret.username,
							password: secret.password,
							server: secret.host,
							database: "xxxxx",
							options: {
								encrypt: true
							}
						}
							console.log("creating config");
						try {
							//let pool = await mssql.ConnectionPool(config);
							let pool = await new mssql.ConnectionPool(config).connect();
							console.log("create connection pool");
							const transaction = await new mssql.Transaction(pool);
							console.log("create transaction");
							transaction.begin(async err => {
								if (err) console.log("Error" + err);
								console.log("getting request object");
								var request = await new mssql.Request(transaction);
								console.log("have request object");
								try {
									console.log("Starting request 1");
									await request
										.input('owner', mssql.UniqueIdentifier, snsMessage.sub)
										.input('email', mssql.VarChar(256), snsMessage.email)
										.input('phone', mssql.VarChar(256), snsMessage.phone_number)
										.input('address', mssql.VarChar(256), snsMessage.address)
										.query(`insert into Users 
												(PK_UUID, EMAIL, PHONE, FIRST_NAME, LAST_NAME, STREET_ADDRESS, CITY, STATE, STATUS, DATE_CREATED)
													VALUES
												(@owner, @email, @phone, 'Test', 'Test', @address, 'xxx','xx','BASIC', Current_Timestamp)`)
									console.log("Request 1 finished");
									const newCompanyID = uuidv4();

									console.log("Starting request 2");
									await request
										.input('owner', mssql.UniqueIdentifier, snsMessage.sub)
										.input('companyID', mssql.UniqueIdentifier, newCompanyID)
										.query(`insert into Company
												(PK_UUID, STATUS, DATE_CREATED, OWNER)
													VALUES
												(@companyID, 'INCOMPLETE', CURRENT_TIMESTAMP, @owner)`)

									console.log("request 2 finished");
									console.log("starting request 3");
									await request
										.input('owner', mssql.UniqueIdentifier, snsMessage.sub)
										.input('companyID', mssql.UniqueIdentifier, newCompanyID)
										.query(`insert into User_Roles
												(PK_UUID, USERS, ROLES, COMPANIES, DATE_CREATED)
													VALUES
												(newid(), @owner,'Company_Owner',@companyID, CURRENT_TIMESTAMP)`)

									console.log("Request 3 finished");
									console.log("Committing transactions");
									await transaction.commit(err => {
										if (err) console.log(err);
										console.log("transactions committed");
										response = {
											'statusCode': 200,
											'body': JSON.stringify({
												message: 'hello world',

											})
										}
										//return err;


										return response
									})
								}
								catch (err) {
									console.log("error caught 1");
									console.log(err);
									await transaction.rollback(err => {
										if (err) console.log(err);

									})
								}

							})
						}
						catch (err) {
							console.log("error caught 2");
							if (err) console.log(err);
						}
					}
					catch (err) {
						console.log("error caught 3");
						console.log(err);
					}
				console.log("Down Here")
				};
