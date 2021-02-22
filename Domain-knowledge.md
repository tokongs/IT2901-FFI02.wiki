# Relevant domain knowledge

## MQTT
MQTT is a publish subscribe message protocol. The  [specification](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.pdf) is managed by the OASIS MQTT Technical Committee and exists in a few different versions. The current generation version is 5.0, but 3.1.1 is still widely in use. A specification called MQTT-SN v1.2 also exists, which is aimed at sensor and other devices in non-TCP/IP networks. 

### Broker
A broker is one of the two central components of MQTT, called a "Server" by the specification. A broker provides an API for tasks such as subscribing to topics and sending messages. The main goal of the broker is to distribute the messages it receives to the correct clients.

### Client
The other central component of MQTT is the client. Clients can act both as "publishers" and "subscribers". A client can ask a broker for a subscription to a topic and will then be subscribed to that topic.

## Differetiated services
Differentiated services, or DiffServ for short, is a method of classifying network traffic. It is a part of the Internet Protocol and makes use of the DS header field. The DS header field is the first 6 bits of the former TOS octet encoding the value DSCP(Differentiated services codepoint).Routers will upon receiving a packet containing the DiffServ marking decide the packer-forwarding behaviour based on the class. See [Wikipedia](https://en.wikipedia.org/wiki/Differentiated_services).

We are following the NATO standard STANAG 4711 Interoperability Point Quality of Service (IP QoS) which specifies how we should label our outgoing traffic. 
