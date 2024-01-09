# How to update bpartners-api project

# I. Update POJA to higher version
In the following, I will explain how to upgrade the POJA version of bpartners-api project. 

Lets go 🚀 

## 1. Get the project
First of all, you need to get the project on your local machine.

```sh
     git clone https://github.com/b-partners/bpartners-api.git
```

## 2. Install or Update POJA-CLI
To install or update _POJA-CLI_, you can refer to the following [documentation](https://pypi.org/project/poja/).

## 3. Upgrade POJA
Now to upgrade POJA, you have to run the following command:

```sh
    cd bpartners-api   

    python -m poja \
      --app-name=bpartners \
      --package-full-name=app.bpartners.api \
      --region=eu-west-3 \
      --ssm-sg-id=/bpartners/sg/id \
      --ssm-subnet1-id=/bpartners/private/subnet1/id \
      --ssm-subnet2-id=/bpartners/private/subnet2/id \
      --output-dir=. \
      --custom-java-deps=poja-custom-java-deps.txt \
      --custom-java-env-vars=poja-custom-java-env-vars.txt \
      --with-database=non-poja-managed-postgres \
      --jacoco_min_coverage=\"0.2\" \
      --with_publish_to_npm_registry=true \
      --ts_client_default_openapi_server_url=api.prod.bpartners.app \
      --ts_client_api_url_env_var_name=REACT_APP_BPARTNERS_API_URL \
      --with-own-vpc=true \
      --with-gen-clients=true \
      --custom-java-repositories=poja-custom-java-repositories.txt \
      --with-snapstart=true \
      --ses-source=contact@bpartners.app
```
Or simply:

```sh
    cd bpartners-api

    python -m poja --poja-conf=poja.yml --output-dir=.
```

The _poja.yml_ file refers to the existing file in the root of the project, where we specify the poja configurations.

And it will regenerate the project, with update _POJA_ features.

## 4. Review changes
As on our project, we have some custom configurations (especially for our tests), we have to make or ignore some changes.

Ignore changes on the following files:

**Ignore the changes on this file because POJA will generate a new empty file**
* doc/api.yml

**Ignore changes on theses files because we use custom github runners**
* .github/workflows/cd-compute.yml
* .github/workflows/ci.yml

**These 4 classes must extends _MockedThirdParties_ instead of directly _FacadeIT_**
* src/test/java/app/bpartners/api/endpoint/event/EventConsumerIT.java
* src/test/java/app/bpartners/api/unit/objectMapper/ObjectMapperTest.java
* src/test/java/app/bpartners/api/unit/SqsMessageAckTyperTest.java
* src/test/java/app/bpartners/api/endpoint/rest/controller/HealthControllerIT.java

And that's it 🎇 !

# II. Add new environment variable to the project
Here I will show _how to add new environment variables in the project_. 

## 1. Set the environment variable for the application
If needed store the variables in AWS SSM Parameter Store.

To set a new environment variable, in _poja-custom-java-env-vars.txt_ add the variable and its value like the following:
> // Assuming we are in the file poja-custom-java-env-vars.txt

> NEW_ENV_VARIABLE: !Sub '{{resolve:ssm:/bpartners/${Env}/new/variable/value}}'

And after re-run the poja-cli command to update the application environment variables, as seen above.

## 2. Set the environment variable for the tests
Now for the tests, we also need to set the new variables. To do so add it to the file _src/test/java/app/bpartners/api/conf/EnvConf.java_ like the following in the **_configureProperties_** method: 
```java
   public class EnvConf {
     void configureProperties(DynamicPropertyRegistry registry) {
       registry.add("new.variable", () -> "value");
     }
   }
```
And now everything should be Okey 👍🏿 
