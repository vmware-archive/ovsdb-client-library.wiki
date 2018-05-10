#### Table of Content
* [Architecture](#architecture)
  * [Passive Connection](#passive-connection)
  * [Active Connection](#active-connection)
  * [Call Methods](#call-methods)
* [Modules](#modules)
  * [JSON-RPC](#json-rpc)
    * [JSON-RPC Protocol 1.0](#json-rpc-protocol)
    * [JSON-RPC Transporter](#json-rpc-transporter)
    * [JSON-RPC Client](#json-rpc-client)
    * [JSON-RPC Server](#json-rpc-server)
    * [Class Diagram](#json-rpc-class-diagram)
  * [OVSDB Client](#ovsdb-client)
    * [OVSDB Management Protocol](#ovsdb-protocol)
    * [Netty Channel Handlers](#netty-channel-handlers)
    * [Netty Channel Initializer](#netty-channel-initializer)
    * [OVSDB Client Implementation](#ovsdb-client-impl)
    * [Class Diagram](#ovsdb-client-class-diagram)

<a name="architecture"/>

# Architecture

The OVSDB client library consists of two modules: OVSDB Client module and JSON-RPC module. OVSDB Client module provides the `OvsdbClient` object which is used by the user to communicate with an OVSDB server. It depends on JSON-RPC module to send JSON-RPC requests and receive JSON-PRC responses. JSON-RPC module is transparent to the user and is independent from the OVSDB logic. [Netty](https://netty.io/) is used for network operations.

![](https://raw.githubusercontent.com/hechaoli/images/master/ovsdb-client-library/OVSDB-Client-Library.png)

A user can get an active `OvsdbClient` object through a passive connection or an active connection. The sequences of two connection types are shown in [Passive Connection](#passive-connection) and [Active Connection](#active-connection) sections respectively. The user will use the `OvsdbClient` object to call OVSDB methods on the OVSDB server, as shown in [Call Methods](#call-methods).

<a name = "passive-connection"/>

## Passive Connectiond

![](https://github.com/hechaoli/images/blob/master/ovsdb-client-library/PassiveConnection.png)

(1) The user starts listening on port 6640 by OvsdPassiveConnectionListener.<br>
(2) OvsdPassiveConnectionListener calls a Netty API to listen on port 6640.<br>
(3) User gets notified when the listening starts successfully.<br>
(4) An OVSDB server actively connects to port 6640.<br>
(5) Netty establishes the connection to the OVSDB server.<br>
(6) One of the Netty handlers creates an `OvsdbClient` object of this connection and notifies the user by the callback provided by the user.

<a name = "active-connection"/>

## Active Connection

![](https://raw.githubusercontent.com/hechaoli/images/master/ovsdb-client-library/ActiveConnection.png)

(1) The user tries to connects to an OVSDB server on `<ip>:<port>` by OvsdActiveConnectionConnector.<br>
(2) OvsdActiveConnectionConnector calls a Netty API to connect to `<ip>:<port>`.<br>
(3) Netty initiates the connection to `<ip>:<port>`.<br>
(4) The connection is established.<br>
(5) One of the Netty handlers creates an `OvsdbClient` object of this connection and notifies the user by the `CompletableFuture` returned to user before.

<a name = "call-methods"/>

## Call Methods

![](https://raw.githubusercontent.com/hechaoli/images/master/ovsdb-client-library/CallMethods.png)

(1) The user calls a method such as `transact()` through `OvsdbClient`.<br>
(2) `OvsdbClient` calls the JSON-RPC API `call()` with method name "transact".<br>
(3) JSON-RPC module converts the request to a JSON string and sends it through the transporter (also supported by Netty). <br>
(4) The transporter converts the string to byte stream and sends it to the OVSDB server.<br>
(5) After processing the request, the OVSDB server sends back the response in byte stream.<br>
(6) The transporter (Netty) converts the byte stream into JSON response string and returns it to JSON-RPC module.<br>
(7) JSON-RPC module converts the result to appropriate type and returns it to the `OvsdbClient`.<br>
(8) The user gets the result.

# Modules

<a name="json-rpc"/>

## JSON-RPC

<a name="json-rpc-protocol"/>

### JSON-RPC Protocol 1.0

From [RFC 7047](https://tools.ietf.org/html/rfc7047):

> The OVSDB management protocol uses [JSON](https://tools.ietf.org/html/rfc4627) for its wire format
> and is based on [JSON-RPC version 1.0](http://www.jsonrpc.org/specification_v1).

Thus the JSON-RPC module in the library implements [JSON-RPC 1.0](http://www.jsonrpc.org/specification_v1).

#### Request
The class that represents a JSON-RPC 1.0 request is: [JsonRpcV1Request](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/model/JsonRpcV1Request.java). It contains 3 members: 
* `String method` - A String containing the name of the method to be invoked.
* `ArrayNode params` - An Array of objects to pass as arguments to the method. The type is [`ArrayNode`](https://fasterxml.github.io/jackson-databind/javadoc/2.6/com/fasterxml/jackson/databind/node/ArrayNode.html) instead of a `List` of `Object` because when a JSON-RPC server deserializes a JSON-RPC request from the received string, it doesn't know the type of the params. Thus, it can only deserializes the params into an `ArrayNode`.
* `String id` - The request id. Though JSON-RPC 1.0 allows an ID to by any type, we define it as `String` for simplicity. 

**Note:** A notification is represented by the same class but with `id` being `null`. 

#### Response
The class that represents a JSON-RPC 1.0 response is: [JsonRpcV1Response](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/model/JsonRpcV1Response.java). It contains 3 members: 
* `JsonNode result` - The Object that was returned by the invoked method. This must be null in case there was an error invoking the method. The type is [`JsonNode`](https://fasterxml.github.io/jackson-databind/javadoc/2.6/com/fasterxml/jackson/databind/JsonNode.html) instead of an `Object` because when a JSON-RPC Client deserializes a JSON-RPC response from the received string, it doesn't know the type of the result. Thus, it can only deserializes the result into a `JsonNode`.
* `String error` - A `String` contains the error invoking the method. It must be null if there was no error.
* `String id` - This must be the same id as the request it is responding to.

<a name="json-rpc-transporter"/>

### JSON-RPC Transporter
Both a JSON-RPC client and a JSON-RPC server depends on a JSON-RPC transporter. The JSON-RPC module doesn't provide an implementation of the transporter. Instead, the upper level application should implement one and pass it to JSON-RPC client or server. The interface of a JSON-RPC transporter is defined as follows:
```java
public interface JsonRpcTransporter {
  void send(JsonNode data) throws JsonRpcTransportException;
  void close();
}
```
[JsonRpcTransporter](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/spi/JsonRpcTransporter.java) defines only two methods: 
* `send()` - Send a `JsonNode` to the remote peer. It throws a `JsonRpcTransportException` if fails to send the data.
* `close()` - Close this transporter. The transporter cannot be reused after `close()` is called.

<a name="json-rpc-client"/>

### JSON-RPC Client
JSON-RPC client interface is defined as follows:
```java
public interface JsonRpcV1Client {
  <T> CompletableFuture<T> call(String id, String method, Class<T> returnType, Object... params)
      throws JsonRpcException;
  void notify(String method, Object... params) throws JsonRpcException;
  void handleResponse(JsonNode responseNode) throws JsonRpcException;
  void shutdown();
}
```
[`JsonRpcV1Client`](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/service/JsonRpcV1Client.java) defines four methods:
* `call()` - Call a RPC method with given params. Request ID is provided by the caller. The return type of this call is also provided so that it knows how to convert the result from a JSON object. This call is asynchronous and returns a `CompletableFurture` of the return value. It throws a `JsonRpcException` if fails to call the method.
* `notify()` - Similar to `call()` but without a request id and return value.
* `handleResponse()` - This is called by the transporter after receiving a response from the peer. A `JsonRpcException` is thrown if it fails to handle the response.
* `shutdown()` - Shut down the client. After it is called, the client cannot be reused.

Implementation of this interface can be found [here](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/service/impl/JsonRpcV1ClientImpl.java). Its constructor is defined as follows:

```java
public JsonRpcV1ClientImpl(
    JsonRpcTransporter transporter, ScheduledExecutorService scheduler,
    long maxTimeout, TimeUnit maxTimeoutUnit) {
    //...
  }
```

The `JsonRpcV1ClientImpl` takes a `JsonRpcTransporter` for sending the request to peer; a `ScheduledExecutorService` for clearing the call context of a request when it times out or when its response never comes( This can be removed after the library is upgraded to Java 9 so that the asynchronous timeout of `CompletableFuture` is supported); and a timeout value of the request and its corresponding time unit. 

<a name="json-rpc-server"/>

### JSON-RPC Server
JSON-RPC server interface is defined as follows:
```java
public interface JsonRpcV1Server {
  void handleRequest(JsonNode requestNode) throws JsonRpcException;
  void shutdown();
}
```
[`JsonRpcV1Server`](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/service/JsonRpcV1Server.java) defines four methods:
* `handleRequest()` - This is called by the transporter after receiving a request from the peer. A `JsonRpcException` is thrown if it fails to handle the request.
* `shutdown()` - Shut down the server. After it is called, the server cannot be reused.

Implementation of this interface can be found [here](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/service/impl/JsonRpcV1ServerImpl.java). Its constructor is defined as follows:

```java
public JsonRpcV1ServerImpl(JsonRpcTransporter transporter, Object requestHandler) {
 //...
}
```

The `JsonRpcV1ServerImpl` takes a `JsonRpcTransporter` for sending response to the peer and a request handler which contains methods annotated with [`JsonRpcServiceMethod`](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/annotation/JsonRpcServiceMethod.java) that are used to handle the JSON-RPC requests. `JsonRpcServiceMethod` has a value that defines the JSON-RPC method name that this Java method can handle. By default, if the value is not set or empty, it is the same as the Java method name.

<a name="json-rpc-class-diagram"/>

### Class Diagram
![](https://raw.githubusercontent.com/hechaoli/images/master/ovsdb-client-library/JSON_RPC_Class_Diagram.png)

<a name="ovsdb-client"/>

## OVSDB Client

<a name="ovsdb-protocol"/>

### OVSDB Management Protocol
All the Java representations of notations defined in [RFC 7047](https://tools.ietf.org/html/rfc7047) are in package [com.vmware.ovsdb.protocol](https://github.com/vmware/ovsdb-client-library/tree/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol).

<a name="netty-channel-handlers"/>

### Netty Channel Handlers
[Netty](https://netty.io/) is an asynchronous event-driven network application framework. It is used in this library for network operations so that we do not need to write raw Java NIO code, which is error-prone. You can find the Netty user guide [here](https://netty.io/wiki/user-guide-for-4.x.html).

In both passive and active connection mode, we need to initialize the Netty channel to the peer by setting up the handler pipeline. The handlers we use are: Idle stat handler, SSL handler (optional), logging handler, JSON decoder, String encoder, heartbeat handler, OVSDB client handler and exception handler.

#### Idle State Handler
[`IdleStateHandler`](https://netty.io/4.0/api/io/netty/handler/timeout/IdleStateHandler.html) triggers an IdleStateEvent when a channel has not performed read, write, or both operation for a while. In this library, only read idle detection is enabled. Idle state handler is a duplex handler.

#### SSL Handler
[`SslHandler`](https://netty.io/4.0/api/io/netty/handler/ssl/SslHandler.html) is responsible for SSL handshake, encryption of outbound data and description of incoming data. This handler is optional and is only added if the user connects/listens with SSL enabled. SSL handler is a duplex handler.

#### Logging Handler
[`LoggingHandler`](https://netty.io/4.0/api/io/netty/handler/logging/LoggingHandler.html) is used to log inbound and outbound data. It can be useful for debugging. By default, the log level of this handler is TRACE. Logging handler is a duplex handler.

#### JSON Decoder
[`JsonNodeDecoder`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/netty/JsonNodeDecoder.java) decodes a `ByteBuf` into a [`JsonNode`](https://fasterxml.github.io/jackson-databind/javadoc/2.6/com/fasterxml/jackson/databind/JsonNode.html). It is an inbound handler. 

#### String Encoder
[`StringEncoder`](https://netty.io/4.0/api/io/netty/handler/codec/string/StringEncoder.html) encodes a `String` into a `ByteBuf`. It is an outbound handler.

#### Connection Handler
[`OvsdbConnectionHandler`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/netty/OvsdbConnectionHandler.java) is responsible for notify the connection of an OVSDB server and handling the channel READ idle event. It has the following jobs:

* After a channel becomes active (connected) and after the SSL handshake is done if any, the handler creates an `OvsdbClient` from the channel and notifies the user with this connection.
* After a channel becomes inactive (disconnected), the handler notifies the user with this disconnection.
* When there is a channel read idle event triggered, the handler sends an "echo" request (heartbeat) to detect the liveness of peer. If after certain number of echo requests the peer still does not response, then the handler will close the channel.

`OvsdbConnectionHandler` is an inbound handler.

<a name="json-rpc-handler"/>

#### JSON-RPC Handler
[`JsonRpcHandler`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/netty/JsonRpcHandler.java) is added to the channel pipeline only when an `OvsdbClient` is created. It depends on a `JsonRpcV1Client` to handle JSON-RPC response and a `JsonRpcV1Server` to handle JSON-RPC request. `JsonRpcHandler` is an inbound handler.

#### Exception Handler
[`ExceptionHandler`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/netty/ExceptionHandler.java) is the last handler in the pipeline and is used to handler any exception that is not handled by previous handlers. It simply close the channel in case of an exception.

#### Arrangement Diagram
The arrangement of the handlers is shown as follows:
![](https://raw.githubusercontent.com/hechaoli/images/master/ovsdb-client-library/NettyHandlerArrangement.png)

<a name="netty-channel-initializer"/>

### Netty Channel Initializer
Both passive and active connection uses [`OvsdbChannelInitializer`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/netty/OvsdbChannelInitializer.java) to initialize the channel by setting up aforementioned handlers. Based on whether this is a passive or active connection channel, the initializer will configure the SSL handler in server mode or client mode. It also decides whether the `OvsdbConnectionHandler` should call the connection callback or complete the `CompletableFuture` after the channel becomes active.

<a name="ovsdb-client-impl"/>

### OVSDB Client Implementation
[`OvsdbClientImpl`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbClientImpl.java) is the implementation of `OvsdbClient` interface. It depends on a `ScheduledExecutorService` and a Netty `Channel`:
```java
public OvsdbClientImpl(ScheduledExecutorService executorService, Channel channel) {
  //...
}
```

A very important thing to notice about an OVSDB client is, it is both a JSON-RPC client and a JSON-RPC server. Because it sends RPC requests such as transact and monitor to an OVSDB server as well as handle requests such as echo and notifications such as update and locked from the OVSDB server. Thus it creates a `JsonRpcV1Client` and a `JsonRpcV1Server`. It also adds a [JSON-RPC handler](#json-rpc-handler) with the created JSON-RPC client and server to the Netty channel handler pipeline.

<a name="ovsdb-client-class-diagram"/>

### Class Diagram
![](https://github.com/hechaoli/images/blob/master/ovsdb-client-library/OvsdbClientClassDiagram.png)