# JBoss cluster

- An host is a physical or a virtual machine.

- A JBoss domain is composed of several hosts.

- Each host has a Process Controller JVM, an Host Controller JVM, and one or several server instances.

- Instances can be consolidated using server groups feature. For instance you can create a production group for all production server, and another group called pre-production.

# Configuration

## Create a slave configuration for domain : 

```
    cp -r $JBOSS_HOME/domain $JBOSS_HOME/slave
```

## Start JBoss using alternate config :

```
    $JBOSS_HOME/bin/domain.sh -Djboss.domain.base.dir=/full/path/to/jboss/home/slave
```

## Change binding interface
```
$JBOSS_HOME/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```