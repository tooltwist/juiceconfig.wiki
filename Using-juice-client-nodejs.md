*juice-client-nodejs* is an npm library that simplifies accessing secure configuration information from a NodeJS application.

### Motivation
In a production environment it is important to store secure credentials - database keys, APIKeys for 3rd party systems, etc - in a safe location. For example, in AWS they might be stored in [Secrets Manager](https://aws.amazon.com/secrets-manager/) or [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html), or in Azure in [Key Vault](https://azure.microsoft.com/en-us/services/key-vault/). This needs to be done from the server side of the application, as secure credentials should never be made public in the browser-based side of the application.

During development this can be a problem - if your application is specifically coded to access one of these secure stores, then during development it will need to access the remote system repeatedly, every time you restart your backend server. This causes delays, may impose costs, and can completely shut down development if you lose network access.

Juice allows you to switch the location where you configuration information stored, based upon an environment variable. In development you typically access a JSON file on your local machine, whilst in production you go to the secure file store.

In each case the code is simple and remains the same - just the environment variable (JUICE_CONFIG) changes.

Note that JUICE_CONFIG defines where to get configuration, but it does not provide credentials to do so, so it's not simply replacing one vulnerability with another. Permission to access the secure file store will need to be granted by the environment in which the application is running. For example, in Amazon AWS your server will be run with a _Role_ or _Policy_ that gives access to the secure storage.




### JUICE_CONFIG Environment Variable

The following are examples to access a local file-system configuration file, and an AWS Secrets Manager.

    export JUICE_CONFIG='file:::/opt/Development/Projects/project-x/config/config-for-juice.json'

    export JUICE_CONFIG='secrets_manager:::ap-southeast-1:::Project-X-Production'


### Access configuration values from your program

![juice-client-nodejs-1](https://user-images.githubusercontent.com/848697/89487557-65db4c80-d7d8-11ea-9c02-9229701b7e68.png)

The access functions are

    juice.string(path, defaultValue)
    juice.integer(path, defaultValue)
    juice.boolean(path, defaultValue)

Typically used like this:

    const value = await juice.string('path.in.config.file', defaultValue)

The default value can be an actual value, or `juice.OPTIONAL` or `juice.MANDATORY`. If you choose MANDATORY and the value is not defined, it is considered a fatal error, and the program will exit if it is not defined (after a nasty error message) and a short delay (to prevent rapid restarts). If the default value is OPTIONAL then null is returned when the value is not found in the configuration information.

If the path leads to a nested definition, it will be returned as an object if that is the way it is defined in the config file. For example:

    await juice.value("db", juice.OPTIONAL)
    // { host: "hello" }



### Configuration
JSON format is used to store configuration information.

![juice-client-nodejs-2](https://user-images.githubusercontent.com/848697/89487573-6f64b480-d7d8-11ea-8a10-c87289e5d4c0.png)

In the config file, it doesn't care how you define the value in the JSON:

    {
      "db": {
        "host": "127.0.0.1"
      }
    }

or...

    {
      "db.host": "127.0.0.1"
    }

In either case juice-client can be accessed using the path `"db.host"`.


### Setting up for Development
To set up your development environment, you typically follow these steps:

1. Create a JSON file containing your config (e.g. /opt/Development/Projects/xxxx/xxxx-config/local-server/volumes/xxxx/myconfig.json)

2. In the script you use to start your application server, set JUICE_CONFIG before you start your server.

      export JUICE_CONFIG=file:::/opt/Development/Projects/xxxx/xxxx-config/volumes/xxxx/....  

3. Add juice-client to your project:

      node install \@tooltwist/juice-client --save

4. Use juice.string() etc in your code, as described above.

Sometimes it's useful to have a different config file for each developer, which can be done in this way...

![juice-client-nodejs-3](https://user-images.githubusercontent.com/848697/89487586-75f32c00-d7d8-11ea-8e68-bdfb6f778edd.png)


### Use in Non-NodeJS environments
For non-nodeJS applications juice-client cannot be used from within the application, but it instead provides a CLI interface to inject configuration values into config files. After installing juice-client using npm, the following command copies from a template to the destination file, replacing instances of $JUICE{path} with values from the config accessed by JUICE_CONFIG.

    node node_modules/@tooltwist/juice-client/bin/juice-cli.js install template/template-server.xml conf/server.xml

This will normally be done immediately prior to starting your server (i.e. not at build time).

This CLI allows juice-client to be used for Java and other languages. For example it can be used for Tomcat, which requires config files under the conf directory.

