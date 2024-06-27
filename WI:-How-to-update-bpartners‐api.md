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
Actually, _POJA-CLI_ is private, so in order to have access to it, contact the administrator for needed credentials.


To install or update _POJA-CLI_, you can refer to the following [documentation](https://pypi.org/project/poja/).

## 3. Upgrade POJA
Now to upgrade POJA, you have to run the following command:

```sh
    cd bpartners-api

    python -m poja --poja-conf=poja.yml --output-dir=.
```

The _poja.yml_ file refers to the existing file in the root of the project, where we specify the poja configurations.

And it will regenerate the project, with update _POJA_ features.

## 4. Review changes
As on our project, we have some custom configurations (especially for our tests), we have to make or ignore some changes.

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
