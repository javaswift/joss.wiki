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
        <property name="httpClient" ref="httpClient"/>
    </bean>

    <bean id="cloudAccount" factory-bean="cloudFactory" factory-method="createAccount"/>
```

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
        **<property name="httpClient" ref="httpClient"/>**
    </bean>
```
