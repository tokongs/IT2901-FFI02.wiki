This page describes how to perform the acceptance tests. The bellow table contains the requirements and what to do to test the behavior.
The first step is obviously to start the broker and make it available to the machine/user running the tests, either locally or remotely. We use Wireshark to inspect the IP packets and MQTT messages to make sure the right messages are send and that the header fields contain the right values. 

Start the broker with ```docker run -p 1883:1883 -v path-to-config-file:/opt/hivemq/conf/config.xml tokongs/ffi02-broker``` if running locally.
All the commands bellow should be prepended with ```docker run --network="host" tokongs/ffi02-test-app``` if using docker for running the client. The tests with two commands(separated with ,) should be executed in two different sessions(terminal windows). 

For testing a standard MQTT client we are using [MQTT CLI](https://hivemq.github.io/mqtt-cli/docs/installation/packages.html). Which has a command for checking what features are working on an mqtt broker.


| Requirement                                            | Test                                                                                            | Command                                               |
|--------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| Client can connect to broker.                          | Connect to broker.                                                                              | `subscribe test`                                      |
| Client can send messages to broker                     | Send a message.                                                                                 | `publish -t test hei`                                |
| Client can establish a subscription.                   | Establish a subscription.                                                                       | `subscribe test`                                      |
| Client can receive message.                            | Use two clients, subscribe with one and publish with the other.                                 | `subscribe test`, `publish -t test hei`                |
| Client can send message with QoS1                      | Send QoS1 message                                                                               | `publish -t hei -q 1`                                |
| Client can receive message with QoS1                   | Use two clients, subscribe with one and publish with the other.                                 | `subscribe test/# -q 1`, `publish -t test hei -q 1`       |
| Client can disconnect from broker.                     | Disconnect from broker.                                                                         | `publish -t test hei`                                   |
| Client can unsubscribe from a topic.                   | Unsubscribe from topic.                                                                         | `unsubscribe test -c 1`                                 |
| Client can be configured with topic priorities.        | The client starts and see the test bellow.                                                      |                                                       |
| Client marks outgoing packets with the right DS value. | Send messages and observe ip packets.                                                           | `publish -p test/# FLASH -t test/1 hei`                 |
| Client successfully retains messages                   | Send message with retain flag and later add a subscriber.                                       | `publish -t test -r hei`, `subscribe test`               |
| Broker can load topic priority config.                 | See that the broker starts and observe the bellow tests.                                        |                                                       |
| Broker marks outgoing packets with the right DS value. | Setup subscriber, publish packet to a pre-configured topic and check packets coming from broker | `subscribe test`, `publish -t test hei`                  |
| Broker prioritizes messages(QoS0 and QoS1).            | Send a lot of messages and collect metrics.                                                     | `synthetic -t flash -t immediate -t test1 -n 1000 -p 1` |