# Definitions

## Host

An host is a physical or a virtual machine.

## Domain

A JBoss domain is composed of several hosts. Each host in the domain has a Process Controller JVM, an Host Controller JVM, and one or several server instances.
Instances can be consolidated using server groups feature. For instance you can create a production group for all production server, and another group called pre-production.

## Components

A component is a deployable artefact which has a standard structure and an interface.

List of deployable components ((N) == activation priority order) :

- rar (connectors) (1)
- jar (libraries, EJB, etc ...) (2)
- war (webapps) (3)
- ear (enterprise applications)
- sar (service archive, jboss specific)

# Configuration

jvm definitions can be overriden in different scope (domain, host, etc ...)

## Create a slave configuration for domain

```
    cp -r $JBOSS_HOME/domain $JBOSS_HOME/slave
```
## Configure slave to connect to master

- Prerequisite : on master, add a user in *ManagementRealm*

- Edit *$JBOSS_HOME/slave/configuration/host.xml*

```xml
    <domain-controller>
        <!-- Alternative remote domain controller configuration with a host and port -->
        <remote host="${jboss.domain.master.address:127.0.0.1}" port="${jboss.domain.master.port:9999}" security-realm="ManagementRealm"/>
    </domain-controller>
```
then in *\<management\>* section, add this :

```xml
<security-realms>
    <security-realm>
        <authentication>[...]</authentication>
        <server-identities>
            <secret value="base 64 encoded password" />
        </server-identities>
    <security-realm>
</security-realms>
```

*login* is specified as *name* attribute for \<host\>

## Start JBoss using alternate config

```
    $JBOSS_HOME/bin/domain.sh -Djboss.domain.base.dir=/full/path/to/jboss/home/slave
```

## Change binding interface
```
$JBOSS_HOME/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```
## Launch jboss-cli in GUI mode

```
$JBOSS_HOME/bin/jboss-cli.sh --connect --gui
```

## Deploy a componenent on all groups

```
deploy <path/to/component> --all-server-groups
```

## Create JMS queue

*Configuration* -> Profile *full* -> *Messaging* -> *Destinations*

# Deployment

## Deployment procedure
 
Common mistake : when using groups, don't forget to assign (*Runtime* -> *Manage deployments* -> *Assign*) your components to the wanted group, otherwise it won't deploy ...

There's several way to deploy components :

- Automatic (add/remove component with *.deploy* / *.undeployed* to *$JBOSS_HOME/deployments* folder). Automatic deployment doesn't change configuration file.
- Partial
- Web console (*Runtime* -> *Manage deployments* -> *Add*)
- Jboss CLI (*cd deployment* -> *deploy \<path/to/war\>*, *--all-server-groups* to deploy on all groups)

## Datasources

**WARNING** : Always check which profile (configuration) is used by server before creating Datasources.

Differences between XA and non XA-datasources : XA data sources handle 2 phases commit protocol (for distributed transactions).

## JDBC driver

From Jboss web console, go to *Runtime* -> *Content-repository* -> *Add*

# JMS (Java Message Service) resources

- Asynchronous message sending.
- Senders and Receivers use queues over a MOM (Message Oriented Middleware).
- It's a unidirectional communication mode.
- To guarantee messages delivery, MOM needs a transactional system and persistence mechanism.
- By default, **No delivery guarantee**

## Transfer modes

- Point to Point (with Queues)
- Publish / Subscribe mode (with Topics)

## EJB

There's three types of EJB :
- EJB Session
- EJB Entity
- EJB MDB (Message Driven Bean) : special type of component dedicated to message reception handling.

## HornetQ

- Jboss full's profile uses HornetQ to provide MOM mechanism.
- With JBoss, there's no differences between logical and pĥysical queues.

# Logs handling

JBoss logging is based on [log4j](http://logging.apache.org/log4j/1.2/). So it's possible to use a custom handler to send several server logs to an Apache Chainsaw instance.

# Security

## Access control

[JAAS](https://en.wikipedia.org/wiki/Java_Authentication_and_Authorization_Service) : J2EE service which allows to define users and permissions.

It's a declarative security model, you can update application configuration to define access control rules, and security constraints.

Security constraints are based on : 

- resources collections.
- roles

An authentication method (Basic Http auth, Client certificate, etc ...) must be defined at server level.

A realm must also be defined.

## Users / Roles from database

Edit security domain *other*, with following configuration :

```xml
<security-domain name="other" cache-type="default">
	<authentication>
	    <login-module code="Remoting" flag="optional">
		<module-option name="password-stacking" value="useFirstPass"/>
	    </login-module>
	    <login-module code="RealmDirect" flag="optional"/>
	    <login-module code="Database" flag="required">
		<module-option name="dsJndiName" value="java:/jdbc/SecurityDS"/>
		<module-option name="principalsQuery" value="select password from t_users where login=?"/>
		<module-option name="rolesQuery" value="select role,'Roles' from t_roles where login=?"/>
	    </login-module>
	</authentication>
</security-domain>
```

**DON'T FORGET TO COPY** *domain.xml* **TO SLAVE CONFIGURATION DIRECTORY**

## Confidentiality

- Generate new auto-signed certificate :
```sh
keytool -genkey -alias dwkey -keyalg RSA -keysize 2048 -keystore dw_identity.jks
```

- Generate CSR
```sh
keytool -certreq -v -alias dwkey -file dw_cert_request.pem -keypass dwkeypass -keystore dw_identity.jks
```

- Import signed cert from CA
```sh
keytool -import -alias dwkey -file dw_cert_reply.pem -keypass dwkeypass -keystore dw_identity.jks -storepass dwstorepass
```
