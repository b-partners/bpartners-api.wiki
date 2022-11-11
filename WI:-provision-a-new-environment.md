# How to provision a new environment
Here, we are going to show you how to provision a new environment.

## Provision event stack
1. Requirements:
    - AWS credentials:

      Make sure the following credentials are set up on GitHub action secrets :
   ```
    * AWS_ACCESS_KEY_ID
    * AWS_SECRET_ACCESS_KEY
   ```

2. Run the cd-event

   Run the CD Event action on the environment you want to provision.


3. Expected outputs

    The following parameters should have been created and stored in AWS Parameter Store:
      ```
         * MailboxQueueUrl in : /bpartners/{Env}/sqs/mailbox-queue-url
         * DeadLetterQueueUrl in : /bpartners/{Env}/sqs/dead-letter-queue-url
         * EventBridgeBusName in : /bpartners/{Env}/eventbridge/bus-name
      ```

## Provision storage stack
1. Requirements:
   - AWS credentials:

     Make sure the following credentials are set up on GitHub action secrets :
   ```
    * AWS_ACCESS_KEY_ID
    * AWS_SECRET_ACCESS_KEY
   ```

2. Run the cd-event

   Run the CD Event action on the environment you want to provision.


3. Expected outputs

   The following parameters should have been created and stored in AWS Parameter Store:
      ```
         * DatabaseSSM in : /bpartners/{Env}/db/url
         * BucketSSM in : /bpartners/{Env}/s3/bucket-name
      ```

## Provision compute stack
1. Requirements:
   - AWS credentials:
    
       Make sure the following credentials are set up on GitHub action secrets :
   ```
    * AWS_ACCESS_KEY_ID
    * AWS_SECRET_ACCESS_KEY
   ```
   - Sonar, Swan and the user access token :

        Make sure these tokens are also set up these token on GitHub action secrets : 
   ```
    * SONAR_TOKEN
    * SWAN_CLIENT_ID
    * SWAN_CLIENT_SECRET
   ```
   - The SSM variables in AWS Parameter store:
   
        The following variables should also be set up manually in AWS Parameter store:
   ```
    * SENTRY_DSN
    * AWS_COGNITO_USERPOOL_ID
    * SPRING_DATASOURCE_USERNAME
    * SPRING_DATASOURCE_PASSWORD
    * SWAN_CLIENT_ID
    * SWAN_CLIENT_SECRET
    * AWS_SSM_SWAN_PROJECT_PARAM
    * FINTECTURE_APP_ID
    * FINTECTURE_APP_SECRET
    * SENDINBLUE_API_KEY
    * SENDINBLUE_CONTACTLIST_ID
   ```
        
    Also make sure that the following variables are set up after provisioning the event-stack and the storage-stack :
    ```
     * AWS_EVENTBRIDGE_BUS
     * AWS_SQS_MAILBOXURL
     * AWS_BUCKET_NAME
     * SPRING_DATASOURCE_URL
    ```
   
2. Run the cd-compute

    Run the CD Compute action on the environment you want to provision.


3. Expected outputs

    There are no expected outputs after running this action.