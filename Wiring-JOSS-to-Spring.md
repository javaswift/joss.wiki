Quick start
-----------
In your application context (ie, probably application-context.xml), you need the following blocks:

```xml
    <bean id="cloudConfig" class="nl.tweeenveertig.openstack.client.factory.AccountConfig">
        <property name="tenant" value="name-of-your-tenant"/>
        <property name="username" value="username"/>
        <property name="password" value="password"/>
        <property name="authUrl" value="http://url.where.you.authenticate"/>
    </bean>

    <bean id="cloudFactory" class="nl.tweeenveertig.openstack.client.factory.AccountFactory">
        <property name="config" ref="cloudConfig"/>
    </bean>

    <bean id="cloudAccount" factory-bean="cloudFactory" factory-method="createAccount"/>
```

Calling account
---------------
In your code, you just make sure you have access to the "cloudAccount" bean. You could use @Autowired, for example.

```java
   @Autowired
   private Account account;
```

The account bean is meant for long-living web applications. The bean will make use of the same token for as long as possible. When the authentication token expires, it is capable of automatically re-authenticating itself.

Your own HTTP client
--------------------

```xml
    <bean id="httpClient" class="org.apache.http.impl.client.DefaultHttpClient">
        <constructor-arg>
            <bean class="org.apache.http.impl.conn.PoolingClientConnectionManager">
                <property name="maxTotal" value="50"/>
                <property name="defaultMaxPerRoute" value="25"/>
            </bean>
        </constructor-arg>
    </bean>

    <bean id="cloudFactory" class="nl.tweeenveertig.openstack.client.factory.AccountFactory">
        <property name="config" ref="cloudConfig"/>
        <property name="httpClient" ref="httpClient"/>
    </bean>
```

Caching
-------


