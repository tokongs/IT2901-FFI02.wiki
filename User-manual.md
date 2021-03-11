# User manual

## Broker

### Topic priorities

When starting the broker it'll load a config file called config.xml from the HIVEMQ_HOME directory. HIVEMQ_HOME is an environment variable specifying where the broker should load config files from. The priorities are specified as an XML object, ```priorities``` bellow the root object ```<hivemq>```. Bellow is an example configuration file.

```xml
<hivemq>
    <listeners>
        <tcp-listener>
            <port>1883</port>
            <bind-address>0.0.0.0</bind-address>
        </tcp-listener>
    </listeners>
    <persistence>
        <mode>in-memory</mode>
    </persistence>

    <priorities>
        <priority>
            <filter>testtopic/#</filter>
            <priority>100</priority>
            <priority-class>FLASH</priority-class>
        </priority>
    </priorities>
</hivemq>
```

```<filter>``` is a standard MQTT topic filter and can contain wildcards(#, +). The inner ```<priority>``` element is the priority as a number where a higher number means a higher priority. ```<priority-class>``` can take on one of the following values, ```["FLASH", "IMMEDIATE", "PRIORITY", "ROUTINE"]```. 

## Client library

The Client library is a modified version of the [HiveMQ MQTT Client](https://github.com/hivemq/hivemq-mqtt-client). Our version can be used in the same way as the normal HiveMQ MQTT Client, but we have added some additional features. 

### Topic priories

When creating the client with the client builder you can specify a priority class(Flash, Immediate, Priority or Routine) to apply to a specific topic or topic filter. An example of how to do this is shown below in Kotlin code, but the same will work in any JVM based language. 

```kotlin
    val client = Mqtt5Client.builder()
        .identifier(UUID.randomUUID().toString())
        .serverHost("broker_hostname")
        .addTopicPriority(TopicPriority(MqttTopicFilter.of("this/will/have/priotity/routine/#"), PriorityClass.ROUTINE))
        .addTopicPriority(TopicPriority(MqttTopicFilter.of("testtopic/#"), PriorityClass.PRIORITY))
        .addTopicPriority(TopicPriority(MqttTopicFilter.of("hello/world/1"), PriorityClass.IMMEDIATE))
        .addTopicPriority(TopicPriority(MqttTopicFilter.of("flash/#"), PriorityClass.FLASH))
        .buildBlocking()
```