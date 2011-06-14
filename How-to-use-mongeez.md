
### Executing the code using Spring integration
    <bean id="mongoUri" class="com.mongodb.MongoURI">
        <constructor-arg value="${mongodb.uri}"/>
    </bean>

    <bean id="mongo" class="com.mongodb.Mongo">
        <constructor-arg ref="mongoUri"/>
    </bean>

    <bean id="mongeez" class="org.mongeez.MongeezRunner">
        <property name="mongo" ref="mongo"/>
        <property name="executeEnabled" value="${migrate}"/>
        <property name="dbName" value="${db.name}"/>
        <property name="file" value="classpath:com/secondmarket/mongo/mongeez.xml"/>
    </bean>