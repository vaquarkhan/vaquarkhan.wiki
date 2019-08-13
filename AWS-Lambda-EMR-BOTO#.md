Sample jobflow

       {
        "Name": "Development Job Flow",
        "Instances": {
           "KeepJobFlowAliveWhenNoSteps": "false",
           "TerminationProtected": "false",
            "InstanceGroups": [{
                "Name": "Master Instance Group",
                "InstanceRole": "MASTER",
                "InstanceCount": 1,
                "InstanceType": "m1.small",
                "Market": "ON_DEMAND"
            }]
          },
        "Steps": [{
             "Name": "Example Streaming Step",
             "ActionOnFailure": "CANCEL_AND_WAIT",
                "HadoopJarStep": {
                    "Jar": "/home/hadoop/contrib/streaming/hadoop-streaming.jar",
                  "Args": [
                      "-input",
                      "s3://elasticmapreduce/samples/wordcount/input",
                      "-output",
                      "s3://examples-bucket/example-output",
                      "-mapper",
                      "s3://elasticmapreduce/samples/wordcount/wordSplitter.py",
                      "-reducer",
                      "aggregate"
                    ]
               }
            }],
          "BootstrapActions": [],
             "NewSupportedProduct": [],
         "AmiVersion": "3.8.0"
        }


------------------------------
- https://docs.aws.amazon.com/emr/latest/APIReference/API_RunJobFlow.html
- https://stackoverflow.com/questions/36706512/how-do-you-automate-pyspark-jobs-on-emr-using-boto3-or-otherwise/37117296#37117296
- http://veekaybee.github.io/2018/01/28/working-with-aws/
- https://stackoverflow.com/questions/26024948/boto-emr-creation-gives-log-uri-is-not-in-the-required-format-error
- https://stackoverflow.com/questions/54512193/is-there-a-standard-set-of-object-oriented-wrappers-for-boto3-driving-aws-elasti
- https://github.com/gofore/aws-emr/blob/master/src/aws-tools/run-jobs.py
- https://stackoverflow.com/questions/26314316/how-to-launch-and-configure-an-emr-cluster-using-boto
- https://stackoverflow.com/questions/49761000/launching-and-terminating-emr-cluster-with-boto3-on-aws-lambda
- https://stackoverflow.com/questions/36706512/how-do-you-automate-pyspark-jobs-on-emr-using-boto3-or-otherwise
- https://stackoverflow.com/questions/50975453/aws-boto3-emr-software-settings-configuration-from-s3/50979001
- https://stackoverflow.com/questions/36706512/how-do-you-automate-pyspark-jobs-on-emr-using-boto3-or-otherwise/50417131#50417131
- https://medium.com/@kulasangar/create-an-emr-cluster-and-submit-a-job-using-boto3-c34134ef68a0
- https://stackoverflow.com/questions/33307754/spark-submit-emr-step-failing-when-submitted-using-boto3-client
- https://stackoverflow.com/questions/45795776/how-to-execute-spark-submit-on-amazon-emr-from-lambda-function
- https://stackoverflow.com/questions/46911082/boto-emr-add-step-and-auto-terminate
- https://stackoverflow.com/questions/46911082/boto-emr-add-step-and-auto-terminate
- https://gist.github.com/meisheep/e3372c63d9152e060070e0e9bdf04bf8
- https://chromium.googlesource.com/external/boto/+/master/boto/emr/connection.py

------------------------------
- https://aws.amazon.com/blogs/big-data/using-aws-lambda-for-event-driven-data-processing-pipelines/