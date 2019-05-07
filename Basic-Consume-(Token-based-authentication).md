This sample demonstrates how to establish a channel connection to the DXL streaming service by using an identity token authentication mechanism. Once the connection is established, the sample repeatedly consumes and displays available records for the consumer group.

The majority of the sample code is shown below:

### Sample Code

```java
Channel channel = new Channel(channelUrl,
                new ChannelAuthToken(token),
                channelConsumerGroup,
                pathPrefix,
                consumerPathPrefix,
                true,
                verifyCertificateBundle,
                extraConfigs,
                new HttpProxySettings(true,
                        "10.20.30.40",
                        8080,
                        "me",
                        "secret"))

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
            final int consumePollTimeoutMs = 500;
            channel.run(consumerRecordCallback, channelTopicSubscriptions, consumePollTimeoutMs);

```

The first step is to create a `Channel` instance, which establishes a channel
to the streaming service. The channel includes the URL to the streaming
service, `channelUrl`, and TOKEN that the client uses to authenticate
itself to the service, `new ChannelAuthToken(token)`. It also includes a certificate, `verifyCertificateBundle` , and HTTP proxy settings `new HttpProxySettings(...)`

The example defines a `consumerRecordCallback` instance which is invoked with the
`consumerRecords` extracted from records consumed from the
channel. The `consumerRecordCallback` function outputs the contents of the
each record, its metadata  and returns `true` to indicate that the channel should
continue consuming records. Note that if the `consumerRecordCallback` function were
to instead return `false`, the `run()` method would stop polling the service
for new records and would instead return.