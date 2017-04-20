# Sending FlatBuffers through Kafka

This guide assumes you are familiar with setting up Kafka Producers and Consumers to exchange simple messages. This will cover particular settings and gotchas in regards to sending Flatbuffers through Kafka.

## Serializers & Deserializers

FlatBuffers are sent as byte arrays, so its necessary to use the appropriate (de)serialization. These are: 
```
org.apache.kafka.common.serialization.ByteArraySerializer
```
for the producer, and
```
org.apache.kafka.common.serialization.ByteArrayDeSerializer
```  
for the consumer. These should be used for the keys and/or values depending on your needs.

## Kafka Producer

The FlatBuffer builder needs to be used to create a FlatBuffer before being sent by the producer. To create a FlatBuffer, you should follow the guides and documentation for creating a schema and generating its code, which can be found on [the FlatBuffers site.](http://google.github.io/flatbuffers/index.html)
