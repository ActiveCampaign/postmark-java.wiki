In order to manage suppressions, you can use suppression endpoints from Postmark API client. 
For details about suppressions check out [suppressions API](https://postmarkapp.com/developer/api/suppressions-api).

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
ApiClient client = Postmark.getApiClient(<server token>);
```

## List all the bounces:

``` java
// retrieve a list of bounces
Bounces bounces = client.getBounces(Parameters.init().build("count", 1).build("offset", 0));
bounces.getBounces().get(0).getBouncedAt();
```

``` java

// retrieve first bounce from bounce list and it's id
Bounces bounces client.getBounces(Parameters.init().build("count", 1).build("offset", 0));
Integer bounceId = bounces.getBounces().get(0).getId()

// retrieve a single bounce by bounce ID
Bounce bounce = client.getBounce(bounceId);
System.out.println(bounce.getDescription());
```

``` java
// retrieve a single bounce dump
BounceDump bounceDump = client.getBounceDump(bounceId);
```

``` java
// activate a single bounce message
Bounces bounces = client.getBounces(Parameters.init().build("count", 1).build("offset", 0).build("inactive",true));
client.activateBounce(bounces.getBounces().get(0).getId());
```