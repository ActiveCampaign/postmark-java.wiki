For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` java
AccountApiClient client = Postmark.getAccountApiClient(<account token>);
```

**Create a Data removal request**

``` java
DataRemoval dataRemoval = new DataRemoval("requestedBy@example.com", "requestedFor@example.com", false);
DataRemovalStatus dataRemovalStatus = accountClient.requestDataRemoval(dataRemoval);
System.out.println(dataRemovalStatus.getStatus());
System.out.println(dataRemovalStatus.getId());
``` 

**Retrieve data removal status**

``` java
DataRemovalStatus dataRemovalStatus = accountClient.getDataRemovalStatus(1);
System.out.println(dataRemovalStatus.getStatus());
System.out.println(dataRemovalStatus.getId());
``` 