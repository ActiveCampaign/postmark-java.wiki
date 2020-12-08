For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
ApiClient client = Postmark.getApiClient(<server token>);
```

List message streams.

``` java 
//Message Streams list
MessageStreams streams = client.getMessageStreams(Parameters.init().build("MessageStreamType","broadcasts"));
System.out.println(streams.getMessageStreams()[0].getName());
```

Retrieve single message stream.

``` java
// Get stream with filter
String streamId="bulk";
MessageStream stream = client.getMessageStream(streamId);
System.out.println(stream.getName());
```

Update message stream

``` java
MessageStream stream = new MessageStream();
stream.setDescription("Igor bulker is now really");
stream.setSubscriptionManagementConfiguration(new SubscriptionManagementConfiguration("Custom"));
MessageStream response = client.setMessageStream("bulk", stream);
```