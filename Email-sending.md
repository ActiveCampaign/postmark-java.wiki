With [Postmark](https://postmarkapp.com/) you can send email super easy. Before diving into this chapter, make sure you have checked out our [getting started page](https://github.com/wildbit/postmark-java/wiki/Getting-Started).

To send a simple email, all you need is to create a mail message object, retrieve Postmark API client and send the message. You can validate the message by validating result of MessageResponse class.

## Deliver a simple message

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

## Sending a message with tag

``` java
Message message = new Message("from@example.com", "chris@example.com", "Hello Postmark! with tag", "Hello body");
message.setTag("testTag");
client.deliverMessage(message);
```

## Sending a message with open tracking enabled

``` java
String htmlBody = "<!DOCTYPE html><html><body>" +
"<p>Hello<a href=\"http://www.google.com\">world</a></p></body></html>";

Message message = new Message("from@example.com", "chris@example.com", "Hello Postmark!", htmlBody);
message.setTrackOpens(true);
client.deliverMessage(message);
``` 

## Sending a message with link tracking enabled

Setting up link tracking is easy. All you need to to is set the message to track links with setting tracking type to: 

* Html
* Text
* HtmlAndText

This will allow Postmark to track emails in text, html body of your message or both.

``` java
Message message = new Message("from@example.com", "chris@example.com", "Hello Postmark!", htmlBody);
message.setTrackLinks(Message.TRACK_LINKS.HtmlAndText);
client.deliverMessage(message);
``` 

       