1. Provision storage
	*Output expected : 
	 DatabaseSSM = /bpartners/{Env}/db/url 
	 BucketSSM = /bpartners/{Env}/s3/bucket-name 

 To run this provision, make sure there is AWS Credentials in Github secrets: 
	 > AWS_ACCESS_KEY_ID 
	 > AWS_SECRET_ACCESS_KEY
	 > AWS_REGION
	 
After all this has been established, you can run cd-storage on github action 
 
2. Compute stack 
	*Input expected: 
  	Make sure these values are in the github secrets before running the action on github action
		> TEST_USER_ACCESS_TOKEN
		> SWAN_CLIENT_ID
		> SWAN_CLIENT_SECRET
		> TEST_SWAN_USER_CODE
		> AWS_SSM_SWAN_PROJECT_PARAM
		> AWS_ACCESS_KEY_ID
		> AWS_SECRET_ACCESS_KEY
		> FINTECTURE_APP_ID
		> FINTECTURE_APP_SECRET
		> ENV
		> AWS_BUCKET_NAME
		> SENDINBLUE_API_KEY
		> SENDINBLUE_CONTACTLIST_ID

After all this has been established, you can run cd-compute on github action 