**Go back to [API Reference](API-Reference)**

A Websocket is a 2-way communication channel between 2 endpoints. In order to initiate a connection, `Client` handpoints connect to `Server` endpoints.

`WebsocketsClient` lets you connect to servers listening for websockets connections and communicate with them.

## WebsocketsClient

To include `WebsocketsClient`:

```c++
#include <tiny_websockets/client.hpp>
```


#### Table Of Contents
1. [Connecting to a Server](#Connecting-to-a-Server)
1. [Sending Messages](#Sending-Messages)
1. [Sending Pings and Pongs](#Sending-Pings-and-Pongs)
1. [Receiving Messages and Events - Callbacks](#Receiving-Messages-and-Events---Callbacks)
1. [Receiving Messages and Events - Blocking](#Receiving-Messages-and-Events---Blocking)

***

### Connecting to a Server

To connect to a server, use:

```c++
bool connect(std::string url);
bool connect(std::string host, int port, std::string path);
```

##### Return Value
A boolean value that indicates if the connection was successfull.

**true:** connection was successfull  
**false:** connection failed 

##### Examples
```c++
// First Form
client.connect("http://server.mydomain.org:8080/echo");
client.connect("ws://server.mydomain.org:8080/echo");
client.connect("server.mydomain.org");

// Second Form
client.connect("server.mydomain.org", 8080, "/echo");
```

***

### Sending Messages

To send data and binary messages you can use:

```c++
// Text Messages
bool send(std::string data);
bool send(const char* data, size_t len);

// Binary Messages
bool sendBinary(std::string data);
bool sendBinary(const char* data, size_t len);
```

##### Return Value
A boolean value that indicates if message was successfully sent.

**true:** successfully sent  
**false:** failed to send 

##### Examples
```c++
client.send("Hello Server");
client.sendBinary(buff, 64);
```

***

### Sending Pings and Pongs
To send data and binary messages you can use:

```c++
bool ping(std::string data = "");
bool pong(std::string data = "");
```

##### Return Value
A boolean value that indicates if the ping/pong was successfully sent.

**true:** successfully sent  
**false:** failed to send 

##### Examples
```c++
client.ping();
client.pong();
client.ping("Ping Data");
client.pong("Pong Data");
```

***

### Receiving Messages and Events - Callbacks
Message can be received either using a blocking or non-blocking interface. 

```c++
// Messages Callback
typedef std::function<void(WebsocketsClient&, WebsocketsMessage)> MessageCallback;
// Messages Listener
void onMessage(MessageCallback callback);

// Events Callback
typedef std::function<void(WebsocketsClient&, WebsocketsEvent, std::string)> EventCallback;
// Events Listener
void onEvent(EventCallback callback);
```

The **onMessage** callback will be called every time a message will be received. In order for the client to proccess new messages the users must call `poll()`.

The **onEvent** callback will be called every time a control frame will be received or when an event happens internally (for example the user closing the socket). In order for the client to proccess new frames the users must call `poll()`.

##### Examples
```c++
// setup messages callback
client.onMessage([](WebsocketsClient& client, WebsocketsMessage msg) {
  if(msg.isText()) {
    std::cout << "Got Text Message: " << msg.data() << std::endl;
  }
});

// setup events callback
client.onEvent([](WebsocketsClient& client, WebsocketsEvent event, std::string payload) {
  switch(event) {
    case WebsocketsEvent::ConnectionOpened:
      // Dispatched when connecting to a server
      break;
    case WebsocketsEvent::GotPing:
      // Dispatched when a ping frame arrives
      break;
    case WebsocketsEvent::GotPong:
      // Dispatched when a pong frame arrives
      break;
    case WebsocketsEvent::ConnectionClosed:
      // Dispatched when the connection is closed (either 
      // by the user or after some error or event)
      break;
  }
});

// check for changes
while(true) {
  client.poll();
}
```

***

### Receiving Messages and Events - Blocking

The blocking interface removes the need for calling `poll()`:
```c++
WebsocketsMessage readBlocking();
```

`readBlocking` will return the first message **or event** received. `readBlocking` can also return `Ping`, `Pong` and `Close` messages.
##### Examples
```c++
// wait for a message and print it
auto msg = client.readBlocking();
if(msg.isText()) {
  std::cout << "Got Text Message: " << msg.data() << std::endl;
} else if(msg.isPing()) {
  std::cout << "Got Ping with payload: " << msg.data() << std::endl;
}
```

***

## Examples

### Basic Usage
```c++
// This function checks if a message is a text message with 
// the content "Hello World" 
bool isHelloWorld(websockets::WebsocketsMessage& msg) {
  if(msg.isText()) {
    return msg.data() == "Hello World";
  } else {
    return false;
  }
}
```

**Go back to [API Reference](API-Reference)**