            			exports.handler = async (event) => {

				console.log(JSON.stringify(event));

				for (const record of event.Records) {

				const data = JSON.parse(Buffer.from(record.kinesis.data, 'base64'));

				//your processing logic

				console.log('cosumer #1', data);

			   }

			};