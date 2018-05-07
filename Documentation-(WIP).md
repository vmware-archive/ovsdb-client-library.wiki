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

Implementation of this interface can be found [here](https://github.com/vmware/ovsdb-client-library/blob/master/json-rpc/src/main/java/com/vmware/ovsdb/jsonrpc/v1/service/impl/JsonRpcV1ClientImpl.java).

<a name="json-rpc-server"/>

### JSON-RPC Server

<a name="json-rpc-class-diagram"/>

### Class Diagram

<a name="ovsdb-client"/>

## OVSDB Client