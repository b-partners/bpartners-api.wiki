# How to provision a new environment
Here, we are going to show you how to provision a new environment.

## Provision event stack
1. Requirements:
    - AWS credentials:

      Make sure the following credentials are set up on GitHub action secrets :
  
        * AWS_ACCESS_KEY_ID
        * AWS_SECRET_ACCESS_KEY

2. Run the cd-event

   Run the CD Event action on the environment you want to provision.


3. Expected outputs

    The following parameters should have been created and stored in AWS Parameter Store:
      
         * MailboxQueueUrl in : /bpartners/{Env}/sqs/mailbox-queue-url
         * DeadLetterQueueUrl in : /bpartners/{Env}/sqs/dead-letter-queue-url
         * EventBridgeBusName in : /bpartners/{Env}/eventbridge/bus

## Provision storage stack
1. Requirements:
   - AWS credentials:

     Make sure the following credentials are set up on GitHub action secrets :
   
        * AWS_ACCESS_KEY_ID
        * AWS_SECRET_ACCESS_KEY
   

2. Run the cd-event

   Run the CD Event action on the environment you want to provision.


3. Expected outputs

   The following parameters should have been created and stored in AWS Parameter Store:
      
       * DatabaseSSM in : /bpartners/{Env}/db/url
       * BucketSSM in : /bpartners/{Env}/s3/bucket-name
    

## Provision compute stack 
1. Requirements:
   - AWS credentials:
    
       Make sure the following credentials are set up on GitHub action secrets :
   
       * AWS_ACCESS_KEY_ID
       * AWS_SECRET_ACCESS_KEY
   

- The SSM variables in AWS Parameter store:
   
        The following variables should also be set up manually in AWS Parameter store:
   
       * SENTRY_DSN as : /bpartners/sentry/dsn
       * SPRING_DATASOURCE_USERNAME as  : /bpartners/{env}/db/username
       * SPRING_DATASOURCE_PASSWORD as : /bpartners/{env}/db/password
       * SWAN_CLIENT_ID as : /bpartners/{env}/swan/client-id
       * SWAN_CLIENT_SECRET as : /bpartners/{env}/swan/client-secret
       * AWS_SSM_SWAN_PROJECT_PARAM as : /bpartners/{env}/swan/project-param-name
       * FINTECTURE_APP_ID as : /bpartners/{env}/fintecture/app-id
       * FINTECTURE_APP_SECRET as : /bpartners/{env}/fintecture/app-secret
       * SENDINBLUE_API_KEY as : /bpartners/{env}/sendinblue/api-key
       * SENDINBLUE_CONTACTLIST_ID as : /bpartners/{env}/sendinblue/contactlist-id
  
        
    Also make sure that the following variables are set up after provisioning the event-stack and the storage-stack :
    
       * AWS_EVENTBRIDGE_BUS in : /bpartners/{env}/eventbridge/bus-name
       * AWS_SQS_MAILBOXURL in : /bpartners/{env}/sqs/mailbox-queue-url
       * AWS_BUCKET_NAME in : /bpartners/{env}/s3/bucket-name
       * SPRING_DATASOURCE_URL in : /bpartners/{env}/db/url
    

   - Sonar, Swan and the user access token :

        Make sure these tokens are also set up these token on GitHub action secrets : 
   
       * SONAR_TOKEN
       * SWAN_CLIENT_ID in : /bpartners/{env}/swan/client-id 
       * SWAN_CLIENT_SECRET in : /bpartners/{env}/swan/client-secret
   
   - Check if for the environment you want to provision, the listenerRuleAvailablePriority is set in cd-compute.yml. Otherwise, you must first set it before running the cd-compute. Also make sure that the value is other than as set for the other envrionments.

2. Run the cd-compute

    Run the CD Compute action on the environment you want to provision.


3. Expected outputs

    There are no expected outputs after running this action.