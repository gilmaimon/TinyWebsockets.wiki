**Go back to [API Reference](API-Reference)**

Websockets communication is made of `Messages` constructed and transmitted as `Fragments`. In *TinyWebsockets*, the `WebsocketsMessage` class is used to represent either a `Frame` or a complete `Message` received by the client.

## WebsocketsMessage

#### Table Of Contents
1. [Payload](#Payload)
1. [Types](#Types)
1. [Fragmented Messages](#Fragmented-Messages)
1. [Validation](#Validation)
1. [Examples](#Examples)

### Payload

To acccess the message's data, use:

```c++
std::string data() const;
```

A message may have no payload or a binary content in it's data field. 

***

### Types
Websockets Messages have types indicated by the `opcode` they were sent with. 

The following methods can help you determine the message's type:

#### Data Types

```c++
bool isText() const;
bool isBinary() const;
```

#### Control Types
```c++
bool isPing() const;
bool isPong() const;
bool isClose() const;
```

***

### Fragmented Messages

In Websockets, a message can be fragmented to smaller individual `Frames`. In *TinyWebsockets* such partial messages (or frames) are also served as WebsocketsMessage object.

Check if a message is part of a stream (is it a fragmented frame) by using:
```c++
// is a message partial
bool isContinuation() const;
```

**Note:**: By default, `TinyWebsockets` will aggregate partial messages for you and only notify you when the message is complete. Because of that, there is no need to check if a message is a continuation if you didn't enable any features for fragmented messages. 

***

### Validation

Sometimes there will be a need to return an empty message. An empty message is a message that represents an error while generating the object. 

For example, a method that returns a WebsocketsMessage object may return an empty message to indicate error. 

**Important:** a message with no payload is not empty!

**Note:** callbacks will never be called by `TinyWebsockets` with an empty message.

```c++
// check if a message is empty and should be ignored
bool isEmpty() const;
```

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