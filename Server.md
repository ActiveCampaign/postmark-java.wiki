Retrieve server:

``` java
// retrieve server
Server server = client.getServer();
String name = server.getName();
``` 

Update server details:

``` java
// update server
Server serverData = new Server();
serverData.setName("new name");
Server response = client.setServer(serverData);
``` 