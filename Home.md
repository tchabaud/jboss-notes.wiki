JBoss config :

- To create a slave configuration for domain : 

```
    cp -r $JBOSS_HOME/domain $JBOSS_HOME/slave
```

- To start JBoss using this config :

```
    $JBOSS_HOME/bin/domain.sh -Djboss.domain.base.dir=/full/path/to/jboss/home/slave
```