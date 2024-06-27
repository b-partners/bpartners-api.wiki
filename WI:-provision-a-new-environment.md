# How to provision a new environment
Here, we are going to show you how to provision a new environment.

## I - Setup AWS Network
1. Create VPC
First of all, before provisionning a new environment for Bpartners-api, you must setup the network configuration in the targeted AWS Cloud.

What you will have to setup, at least, are the following:

    > 1 VPC
    > 2 private subnets
    > 1 Nat Gateway with an Elastic IP
    > 1 security Group

2. Configure SSM Variables for Network
Then, configure the following parameters in SSM:

    > /bpartners/sg/id: this will refers to the Security Group id
    > /bpartners/private/subnet1/id: this will refers to the id of the first Private Subnet
    > /bpartners/private/subnet2/id: this will refers to the id of the second Private Subnet

## II - Setup Database Creation Configurations
Once the Network is configured, you will need to set the following parameters:
    > /bpartners/${Env}/db/username: this is where we are going to set the database Master Username
    > /bpartners/${Env}/db/password: this is where we are going to set the database Master Password

## III - Configure Github Actions Secrets and Variables
1. Github Actions Secrets
The following secrets are needed to be set as GHA Secrets:
    > `PREPROD_AWS_ACCESS_KEY_ID` and `PROD_AWS_ACCESS_KEY_ID` for storing the access keys id

    > `PREPROD_AWS_SECRET_ACCESS_KEY` and `PROD_AWS_SECRET_ACCESS_KEY` for storing the secret access keys

    > `POJA_AWS_ACCESS_KEY_ID` and `POJA_AWS_SECRET_ACCESS_KEY` for storing the credentials to access _POJA-CLI_

    > `POJA_GH_USERNAME` and `POJA_GH_TOKEN` which will refer to username and personal access token of a user that has access to poja repositories

    > `POJA_GH_TOKEN_FOR_CONVENTIONAL_CHANGELOG` to store a personal access token of a user that has write access of Bpartners-api repo

    > `SONAR_TOKEN`: will store sonar token

2. Github Actions Variables
The following variables are also to be set:
    > `AWS_ACCOUNT_ID`: will store the AWS account id of the cloud to deploy the api
    
    > `CODEARTIFACT_DOMAIN_NAME` and `CODEARTIFACT_REPOSITORY_NAME`: refer to the AWS Codeartifact domain name and repository name where we will deploy the typescript-client later

    > `SONAR_ORG`, `SONAR_PJ_KEY` and `SONAR_PJ_NAME`: to specify the sonar organisation name, the project key and the project name
