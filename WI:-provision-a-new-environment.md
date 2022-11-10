# Provision new environment 
Here we are going to show you how to provision a new environment

## Provision storage stack
1. Required: AWS Credentials

    Make sure the AWS credentials are set up on Github action secrets. 
    Here they are:

        * AWS_ACCESS_KEY_ID
        * AWS_SECRET_ACCESS_KEY

2. Run the cd-storage on GHA 

    Depending on the environment to provision, run the cd-storage on.

3. Expected output:

    These parameters should be stored in AWS Parameter Store:

        *  DatabaseSSM = /bpartners/{Env}/db/url 
        *  BucketSSM = /bpartners/{Env}/s3/bucket-name 

***

## Provision compute stack 
1. Required: AWS Credentials 

    Refers to (1) in provision storage

2. Expected inputs:

    These should be provided in GHA secrets:

       * TEST_USER_ACCESS_TOKEN
       * SWAN_CLIENT_ID
       * SWAN_CLIENT_SECRET
       * TEST_SWAN_USER_CODE
       * AWS_SSM_SWAN_PROJECT_PARAM
       * FINTECTURE_APP_ID
       * FINTECTURE_APP_SECRET
       * ENV
       * AWS_BUCKET_NAME
       * SENDINBLUE_API_KEY
       * SENDINBLUE_CONTACTLIST_ID

3. Run the cd-compute on GHA
    
    As for the cd-storage, run the cd-compute on the branch you want to provision.

***

## Provision event stack
1. Required: AWS Credentials

     Refers to (1) in provision storage

2. Expected inputs: 

    These parameters should be stored in AWS Parameter Store: 

    * DeadLetterQueueUrl : /bpartners/{Env}/sqs/dead-letter-queue-url
    * EventBridgeBusName : /bpartners/{Env}/eventbridge/bus-name
    * MailBoxQueueUrl : /bpartners/{Env}/sqs/mailbox-queue-url


3. Run the cd-event on GHA
 
     As for the cd-storage, run the cd-event on the branch you want to provision.
