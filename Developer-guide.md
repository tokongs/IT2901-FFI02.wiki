# Developer guide

## Client

Our MQTT Client library is a modified version of [HiveMQ MQTT Client](https://github.com/hivemq/hivemq-mqtt-client). It has all of the original functionality with some additions. We have among other things changed the ClientBuilder interface to allow for setting topic priories. New java files can be found in the package **com.hivemq.client.extensions**.