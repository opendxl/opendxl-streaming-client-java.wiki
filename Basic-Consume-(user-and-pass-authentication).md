This sample demonstrates how to establish a channel connection to the DXL streaming service by using user and password credentials authentication mechanism. Once the connection is established, the sample repeatedly consumes and displays available records for the consumer group.

The majority of the sample code is shown below:

### Sample Code

```java
...
final String channelUsername = "me";
final String channelPassword = "secret";
...
httpProxySettings = new HttpProxySettings(true,
        "10.20.30.40",
        8080,
        "me",
        "secret");

Channel channel = new Channel(channelUrl,
        new ChannelAuthUserPass(channelUrl,
                channelUsername,
                channelPassword,
                null,
                verifyCertificateBundle,
                httpProxySettings),
        channelConsumerGroup,
        null,
        null,
        true,
        verifyCertificateBundle,
        extraConfigs,
        httpProxySettings)


// Create object which processCallback() method will be called back upon by the run method (see below)
// when records are received from the channel
ConsumerRecordProcessor consumerRecordCallback = new ConsumerRecordProcessor() {

    @Override
    public boolean processCallback(ConsumerRecords consumerRecords, String consumerId) {
        // Print the payloads which were received. 'payloads' is a list of
        // dictionary objects extracted from the records received from the
        // channel.
        System.out.println(new StringBuilder("Received ")
                .append(consumerRecords.getRecords().size())
                .append(" records")
                .toString());

        for (ConsumerRecords.ConsumerRecord record : consumerRecords.getRecords()) {

            System.out.println("topic = " + record.getTopic());
            System.out.println("partition = " + record.getPartition());
            System.out.println("offset = " + record.getOffset());
            System.out.println("sharding key = " + record.getShardingKey());
            System.out.println("headers = " + record.getHeaders());
            System.out.println("payload = " + record.getPayload());
            System.out.println("decoded payload = " + new String(record.getDecodedPayload()));
            System.out.println("");

        }

        // Return 'True' in order for the 'run' call to continue attempting to consume records.
        System.out.println("let commit records");
        return true;
    }
};

// Consume records indefinitely
channel.run(consumerRecordCallback, channelTopicSubscriptions);
```

The first step is to create a `Channel` instance, which establishes a channel
to the streaming service. The channel includes the URL to the streaming
service, `channelUrl`, and credentials that the client uses to authenticate
itself to the service, `channelUsername` and `channelPassword`. It also includes a certificate, `verifyCertificateBundle` , and HTTP proxy settings `httpProxySettings` created previously.