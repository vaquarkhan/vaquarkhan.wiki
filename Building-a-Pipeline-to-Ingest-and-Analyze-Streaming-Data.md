Learning Objectives
check_circle
Create a Kinesis Data Stream.
keyboard_arrow_up
Create a Kinesis Data Stream and send data to that stream.

Log into the AWS console and Jupyter notebook.
Take advantage of the code in the Jupyter notebook in order to create the Kinesis Data Stream.
Wait for the stream to be created in the AWS console and then run the additional code in order to send data into the stream and read data out of the stream.
check_circle
Create a Kinesis Analytics Application
keyboard_arrow_up
Create a Kinesis Analytics application that reads data from the Kinesis Data Stream you created:

Navigate to the AWS console and the Kinesis Analytics Section.
Run the code in the Jupyter notebook in order to send data into your data stream.
Create a Kinesis Analytics application that uses the Kinesis Data Stream you created as a source.
Use the Kinesis Analytics application and the SQL code in the Jupyter notebook in order to aggregate the total orders by item type every ten seconds.


------------------------------------

Building a Pipeline to Ingest and Analyze Streaming Data
Introduction
In this hands-on lab, we will learn how to create, send data to, and get data from a Kinesis Data Stream.

Solution
Log in to the live AWS environment using the credentials provided. Make sure you're in the N. Virginia (us-east-1) region throughout the lab. In the AWS console, navigate to Kinesis.

Then, open a new browser tab and log in to the Jupyter notebook using the provided credentials. Once you're logged in, open the KinesisSDK.ipynb notebook.

Creating and Interacting with a Kinesis Data Stream using the AWS SDK for Python - Boto3
In the Jupyter notebook, run the command listed in the first cell.
Once it's finished running, run the next cell.
Run the next cell to set some variables.
Run the next cell to create the Kinesis Data Stream.
In the AWS console, on the Kinesis page, click Get started.
Click Create data stream.
Click Dashboard in the left-hand menu, and refresh the page to see if you don't yet see the data stream we created.
In the Jupyter notebook, run the next cell to write a function that will add data to our stream.
Make sure the stream is created by checking the Kinesis dashboard, and then run the next cell in the Jupyter notebook to run the function a few times to send the data into the stream.
Run the next cell to check out the data.
Analyzing Streaming Data with SQL and Kinesis Analytics
In the Jupyter notebook, run the next cell to use Kinesis Analytics to analyze the streaming data.
In the AWS console, click to open our data stream.
Right-click Data Analytics in the left-hand menu to open it in a new browser tab.
On the Kinesis Analytics page, click Create application.
Give it an Application name of "penguin-app", and click Create application.
On the penguin-app page, click Connect streaming data.
On the Connect streaming data source page, set the following values:
Source: Kinesis stream
Kinesis stream: our-penguin-stream
Record pre-processing: Disabled
Access permissions: Choose from IAM roles that Kinesis Analytics can assume
IAM role: Select the one listed
Click Discover schema.
Click Save and continue.
On the penguin-app page, click Go to SQL editor.
In the dialog, click Yes, start application.
In the Jupyter notebook, copy the SQL code for Kinesis Analytics.
On the Real-time analytics page in the AWS console, paste in the code.
Click Save and run SQL.
After a couple minutes, you should see the real-time analytics start populating below.
Conclusion