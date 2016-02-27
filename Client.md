# DeependClient

The client is relatively easy to setup. I'll guide you through everything here, and further details
about components can be found throughout the wiki. This is just to get you started.

## Implementation
```java
//  This will create a new client, the application is what
//  makes the client do anything
DeependClient client = new DeependClient(new ExampleApplication());
//  The client "starts" as soon as it's constructed, and will be
//  running on a separate thread. No thread safety measures has
//  to be put in place by you.
```

Now let's create the application:

```java
public class ExampleApplication implements DeependClient.DeependClientApplication {
  @Override
  public void registerFactories() {
    // This is where we register the factories, that makes the client
    // adapt to your project.
  }

  @Override
  public void registerObjectMappings(ObjectManager objectManager) {
    // This is used to register mappings from DeependObjects to
    // internal objects, that will be used throughout the client
  }

  @Override
  public void registerInitialRequests(DeependClient client){
    // This is used to register outgoing requests, that
    // will be sent out as soon as the client has established a
    // connection to the server
  }
}
```

### #registerObjectMappings
```java
@Override
public void registerObjectMappings(ObjectManager objectManager) {
  // Use the object manager to bind any DeependObject implementations to
  // their specified object types

  // Makes use of GamePlayers in the data channels 
  objectManager.registerMapping(GamePlayer.class); 
}
```

## Shutting the client down
The client should be shutdown with a `ShutdownRequest`, like this:
```java
DeependClient.getInstance().addPendingRequest(new ShutdownRequest());
```
This makes sure that all pending requests registered before, will be
sent without any problems.

## .deepend/
Make sure that you've put the .deepend/ folder in the path of your executable. Otherwise you'll get message keys rather than messages in the logging. These aren't automatically copied, as they should be distributed by the application vendor

## Example
An example implementation of the client can be found [HERE](https://github.com/DeependProject/Deepend/blob/master/Client/src/main/java/com/minecade/deepend/client/DeependClient.java).