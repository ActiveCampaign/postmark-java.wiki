With [Postmark](https://postmarkapp.com/) you can send email super easy. Before diving into this chapter, make sure you have checked out our [getting started page](https://github.com/wildbit/postmark-java/wiki/Getting-Started).

To send a simple email, you do the following:

``` java

String htmlBody = "<!DOCTYPE html><html><body>" +
"<p>Hello<a href=\"http://www.google.com\">world</a></p></body></html>";
        
// create a simple email message
Message message = new Message("from@example.com", "john@example.com", "Hello from Postmark!", htmlBody);
message.setReplyTo("support@example.com");

// Deliver a simple message
ApiClient client = Postmark.getApiClient(<server token>);
MessageResponse response = client.deliverMessage(message);
System.out.println(response.getMessage());
```

In this simple example we sent an email and retrieved the response message.      