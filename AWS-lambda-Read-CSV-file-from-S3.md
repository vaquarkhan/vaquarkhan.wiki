- Read CSV file from S3
- Truncate the table
- Insert the data

-------------------------------------------------------------

emp.csv

                  EMPNO,ENAME,JOB
                  7839,KING,PRESIDENT
                  7698,BLAKE,MANAGER
                  7782,CLARK,MANAGER
                  7566,JONES,MANAGER




Lambda function node js :

			const aws = require('aws-sdk');
			const s3 = new aws.S3();
			const parse = require('csv-parser');
			const oracledb = require('oracledb');
			const dbConfig = require('./config/dbconfig.js');

			let connection;
			const sql = `insert into emp values (:1, :2, :3)`;

			exports.handler = (event, context, callback) => {

				const data_arr = [];
				const bucket = event.Records[0].s3.bucket.name;
				const objectkey = event.Records[0].s3.object.key;
				const params = { Bucket: bucket, Key: objectkey };

				var file = s3.getObject(params).createReadStream();

				file.pipe(parse())
					.on('data', function (data) {
						const parsed_data = JSON.parse(JSON.stringify(data));
						const values = Object.values(parsed_data);
						data_arr.push(values);
					})
					.on('end', function () {
						insert();
					});

				async function insert() {
					try {
						connection = await oracledb.getConnection(dbConfig);

						console.log("Truncating Table");
						let truncate = await connection.execute(`truncate table emp`);
						console.log(truncate);

						console.log("Inserting data to emp");
						result = await connection.executeMany(sql, data_arr, { autoCommit: true });
						console.log(result);
					} catch (err) {
						console.error(err);
					} finally {
						if (connection) {
							try {
								await connection.close();
							} catch (err) {
								console.error(err);
							}
						}
					}
				}
			}



