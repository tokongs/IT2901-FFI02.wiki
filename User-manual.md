# User manual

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