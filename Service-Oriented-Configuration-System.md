The Service Oriented Configuration System utilizes a custom Spring Cloud Config server connected to a secured git to provide central managed and tracked configuration for all services.

**What is Spring Cloud Config:**

Spring Cloud Config provides server and client-side support for externalized configuration in a distributed system. With the Config Server you have a central place to manage external properties for applications across all environments. The concepts on both client and server map identically to the Spring Environment and PropertySource abstractions, so they fit very well with Spring applications, but can be used with any application running in any language. As an application moves through the deployment pipeline from dev to test and into production you can manage the configuration between those environments and be certain that applications have everything they need to run when they migrate. The default implementation of the server storage backend uses git so it easily supports labelled versions of configuration environments, as well as being accessible to a wide range of tooling for managing the content. It is easy to add alternative implementations and plug them in with Spring configuration.

**Spring Cloud Config Documentation:**

https://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html

_Why?:_
The Config Server is a central place to manage and secure external properties for applications across all environments. Using this means 0 configuration items are stored on the AWS ECS platform as a service making the entire system more secure and scale-able. It also means very minimum configuration items are necessary inside the docker containers and deploy-able objects. All around this creates a easily tracked, audited and secure platform.

**Basic Architecture:**

![](https://github.com/lcutlipmason/Designs/blob/master/images/config-server.png)


**Git Repostiory:**

Git Repository will be a central repository for non-prod with another repository for staging & prod.

**Sample Data Exchange Application Service Layout (DEV):**

This is an example of how each environment's properties files will be stored.
* DEV
* * properties.yaml
* QA
* * properties.yaml



**Repository Security:**

All controls inherited from GIT server (atm GITHUB)

Config Server has a non-shared SSH Key that allows read only access to only the Config Repository, Prod and Non-Prod are separate repositories and thus do not share keys. The only branch in use by the Configuration Server is the master branch. Only SCM has write access to the master branch for prod, non-prod is controlled by development lead and scm. All Developers will have read access and the ability to create a custom branch for changes that are then merged to the master branch for releases.

**Repository Auditing:**

All controls inherited from GIT server (atm GITHUB)

**Data At Rest Encryption:**

Utilizing the Encryption/Decryption Feature (http://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html#_encryption_and_decryption) to encrypt all passwords/usernames and other sensitive data while at rest inside the secure git repository.

**Config Server Security:**

Goals are oAuth2 API Tokens for server and client authorization and SSL for data in transit encryption.