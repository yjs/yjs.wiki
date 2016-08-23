*Note: these docs may be outdated. Please feel free to contact [us](yjs@dbis.rwth-aachen.de) if you need help.*

If you want to integrate Yjs in you existing project, you most likely already set up some infrastructure to communicate with your clients. Maybe you have a paid plan at [pusher](https://pusher.com/), or you are really into [Socket.io](http://socket.io), or you rather want to use [Matrix](http://matrix.org/) as an underlying communication protocol. You can build your own connector! It's easy!

In this article I'll explain how you can create your own connector. You can use _any_ communication protocol - whether it is P2P based, federated, or client-server.

## Choose a Sync Method
There are two ways how your clients can synchronize with each other. The XMPP connector actually supports both sync methods. But it is totally fine if you only choose one of them:


<dl>
  <dt>SyncAll Sync Method</dt>
  <dd>
This sync method originates from the original WebRTC connector. Everyone synchronizes with each other: Right after the connection is created, the peers exchange a state vector, and then send all the remaining Operations to the other users. After that, the connector only has to make sure that all sent operations reach all the other peers. I got feedback that this is the prefferred method to use, because there is no set-up involved when using a connector that implements this sync method. This method is fine and efficient for small networks, but is not well suited for a lot of users.
  </dd>
  <dt>Master-Slave Sync Method</dt>
  <dd>
Here, we have one or several *master* clients online that serve as the endpoint for the syncing process of the *slaves*. Therefore, you only have to sync once, even if there are thousands of users online. Still, operations can be published p2p (they don't have to go through the master-client). But you have to make sure that the master client(s) have a high uptime. They should not leave the session while a user syncs with it. If you want to implement a nodejs server, that runs on your server/cloud to preserve the state of the shared document, this method is a very good choice.
  </dd>
</dl>

### Implement a Connector
When you decided which method to use, you can start to implement it.

### Initializing the Connector
As you probably know, you initialize an instance of Y like this:
```javascript
  var y = new Y(connector)
```

We say, that the connector is now bound to Y. This process involves copying all the properties of the [ConnectorClass](https://github.com/y-js/yjs/blob/master/lib/ConnectorClass.coffee) to the `connector`. At some point you have to *initialize* the connector with the chosen sync method, the *role*, and a unique *user_id*. You can do this at any moment, even after the user created properties on the shared document.

```javascript
// call this when the communication protocol is completely set up
// and is ready to propagate messages
var when_bound_to_y = function(){
  // when the connector is bound to Y,
  // e.g. by creating a new instance of Y,
  // initialize the connector with the required parameters.
  // You must specify `role`, `syncMethod`, and `user_id`
  connector.init({
    role : "slave", // or "master"
    syncMethod : "syncAll", // or "master-slave"
    user_id : user_id
  });
};

if(connector.is_bound_to_y){
  // The connector is already bound to Y, so we can execute
  // `when_bound_to_y` immediately
  when_bound_to_y();
} else {
  // The connector has not yet been bound to Y
  // on_bound_to_y is called when the connector is bound to Y
  connector.on_bound_to_y = when_bound_to_y;
}
```

### Collaborator joins / leaves a session
Whenever a user joins or leaves a session, you have to notify the connector class that it happened.

Let the `protocol` variable be some communication protocol that supports events.

```javascript
protocol.on("userJoinedSession", function(user){
  // a new user joined the session.
  // Notify the connector class, if the connector
  // is already initialized
  if(connector.is_initialized){
    // you must specify the id and
    // the role ("master" or "slave") of the user
    connector.userJoined(user.id, user.role);
  }
});
```

```javascript
protocol.on("userLeftSession", function(user){
  // a user left the session.
  // Notify the connector class, if the connector
  // is already initialized
  if(connector.is_initialized){
    // you must specify the id
    connector.userLeft(user.id);
  }
});
```

### Specify how to send and receive messages
You must specify how to *send*, *broadcast*, and how to *receive* messages. A message is a json object that may contain numbers, and strings. It is your responsibility that they arrive. In order to prevent encoding issues you may want to transform the object to a string with `JSON.stringify(message)` and parse it back with `JSON.parse(string_message)`.

##### 1. How to send a message to a specific user

```javascript
connector.send = function(user_id, message){
  protocol.send(user_id, JSON.stringify(message));
}
```

##### 2. How to broadcast a message to all users

Maybe your protocol supports broadcasting. Otherwise you could send the message to all users directly too.

```javascript
connector.broadcast = function(message){
  protocol.broadcast(JSON.stringify(message));
}
```

##### 3. How to receive a message

You have to check if the connector is already initialized, otherwise the `receiveMessage` method may not exist yet!

```javascript
protocol.on("message", function(message){
  // The client received a message
  // Check if the connector is already initialized,
  // only then forward the message to the connector class
  if(connector.is_initialized){
    connector.receiveMessage(user_id, JSON.parse(message));
  }
})
```

# Conclusion
Creating a connector isn't that hard. It is something that distinguishes Yjs from similar frameworks. You can choose a communication protocol that fits your requirements, and integrates well into your existing infrastructure.

The [webrtc connector](https://github.com/y-js/y-webrtc) is a great starting point for your connector project, because it is pretty well documented. You can use it even if you choose the master-slave sync method. 

Furthermore, if you are a fan of AngularJs, you may want to check out @cphyc's [gist](https://gist.github.com/cphyc/03f153ebf4ccf265805e) on how to implement Yjs, and an EasyRTC connector as an AngularJs module.
