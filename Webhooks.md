For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
ApiClient client = Postmark.getApiClient(<server token>);
```

**Get list of available webhooks**

``` java
Webhooks webhooks = client.getWebhooks();

// get URL of the first webhook in the list
webhooks.getWebhooks().get(0).getUrl();
```

To retrieve webhooks per stream:

``` java
Webhooks webhooks = client.getWebhooks(Parameters.init().build("messageStream", "outbound"));
```

**Get webhook by ID**

``` java
Webhooks webhooks = client.getWebhooks();
Integer webhookId = webhooks.getWebhooks().get(0).getId();

// get webhook by ID
Webhook webhook = client.getWebhook(webhookId);
``` 

**Create a new webhook**

``` java
WebhookTriggers triggers = new WebhookTriggers();
triggers.setBounce(new BounceWebhookTrigger(true));
triggers.setClick(new WebhookTrigger(true));

Webhook webhookToCreate = client.createWebhook(new Webhook("http://example.com", triggers));

// create a new webhook
Webhook response = client.createWebhook(webhookToCreate);
```

**Update webhok by ID**

``` java
Webhook webhookUpdated = client.setWebhook(12345, new Webhook("http://example-changed.com"));
```

**Delete webhook by ID**

``` java
String response = client.deleteWebhook(webhookId);
```