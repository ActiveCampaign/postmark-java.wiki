In order to manage suppressions, you can use suppression endpoints from Postmark API client. 
For details about suppressions check out [suppressions API](https://postmarkapp.com/developer/api/suppressions-api).

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
ApiClient client = Postmark.getApiClient(<server token>);
```

List all the suppressions:

``` java
String messageStream = "outbound";
Suppressions suppressions = client.getSuppressions(messageStream);

for (Suppression s: suppressions.getSuppressions()) {
 System.out.println(s.getEmailAddress());
}
```

Create suppressions:

``` java
String messageStream = "outbound";
String[] addresses = { "nothing+test@wildbit.com", "nothing+test2@wildbit.com"};
SuppressionStatuses createStatuses = client.createSuppressions(messageStream, new SuppressionEntries(addresses));
```

Delete suppressions:

``` java
String messageStream = "outbound";
String[] addresses = { "nothing+test@wildbit.com", "nothing+test2@wildbit.com"};
SuppressionStatuses deleteStatuses = client.deleteSuppressions(messageStream, new SuppressionEntries(addresses));
```