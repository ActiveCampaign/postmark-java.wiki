``` java
// delivery stats
DeliveryStats deliveryStats = client.getDeliveryStats();
System.out.println(deliveryStats.getBounces().get(0).getName());
System.out.println("\n\n");
``` 
``` java
// bounce list
Bounces bounces = client.getBounces(Parameters.init().build("count", 1).build("offset", 0));
System.out.println(bounces.getBounces().get(0).getBouncedAt());
```

``` java
// bounce ID
Bounce bounce = client.getBounce(bounceId);
System.out.println(bounce.getDescription());
```

// bounce ID dump
System.out.println("BOUNCE DUMP");
BounceDump bounceDump = client.getBounceDump(bounceId);
```

``` java
// bounce ID activate
String bounceActivate = client.activateBounce(bounceId);
System.out.println(bounceActivate);
```

``` java
// bounce tags
ArrayList<String> bounceTags = client.getBounceTags();
System.out.println(bounceTags);
```