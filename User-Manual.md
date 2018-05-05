#### Table of Contents  
* [Interfaces](#interfaces)  
  * [OvsdbActiveConnectionConnector](#active)
    * [Get an Instance](#active-instance)
    * [Connect](#active-connect)
    * [Connect with SSL](#active-connect-ssl)
  * [OvsdbPassiveConnectionListener](#passive)
    * [Get an Instance](#passive-instance)
    * [Start Listening](#passive-start-listening)
    * [Start Listening with SSL](#passive-start-listening-ssl)
    * [Stop Listening](#passive-stop-listening)
  * [OvsdbClient](#ovsdb-client)
    * [List Databases](#list-dbs)
    * [Get Schema](#get-schema)
    * [Transact](#transact)
    * [Monitor](#monitor)
    * [Monitor Cancellation](#cancel-monitor)
    * [Lock](#lock)
    * [Steal](#steal)
    * [Unlock](#unlock)
    * [Get connection info](#get-connection-info)
    * [Shutdown](#shutdown)
  * [Example](#interface-example)
* [Configurations](#configurations)
  * [Channel Read Idle Timeout](#channel-read-idle-timeout)
  * [Channel Read Idle Max Limit](#channel-read-idle-max)
  * [RPC Request Timeout](#rpc-timeout)
  * [Example](#properties-example)

<a name="interfaces"/>

# Interfaces 
Three most important interfaces are: [OvsdbActiveConnectionConnector](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbActiveConnectionConnector.java), [OvsdbPassiveConnectionListener](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbPassiveConnectionListener.java) and [OvsdbClient](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbClient.java). 

<a name="active"/>

## OvsdbActiveConnectionConnector
This interface can be used to actively connect to an OVSDB server. And the OVSDB server should passively listen on a port (typically 6640) for the connections.
### Get an Instance
This interface contains two methods: `connect()` and `connectWithSsl()`. This interface has one implementation: [OvsdbActiveConnectionConnectorImpl](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbActiveConnectionConnectorImpl.java). Its constructor takes an `ScheduledExecutorService` for asynchronous operations. To construct a OvsdbActiveConnectionConnector:
```java
ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor(); 
OvsdbActiveConnectionConnector connector = new OvsdbActiveConnectionConnectorImpl(executorService);
```
<a name="active-connect"/>

### Connect
```java
CompletableFuture<OvsdbClient> connect(String ip, int port);
```
`connect()` method takes an IP address and a port. It returns a CompletableFuture of `OvsdbClient`. This call establishes a TCP connection to an OVSDB server on specified ip:port. It may only be used in testing but not production. An `OvsdbClient` can be retrieved from the returned CompletableFuture once the connection is established:
```java
OvsdbClient ovsdbClient = connector.connect("192.168.11.2", 6640).join();
```

<a name="active-connect-ssl"/>

### Connect With SSL
```java
CompletableFuture<OvsdbClient> connectWithSsl(String ip, int port, SslContext sslContext);
```
This method is similar to `connect()` but instead of establishing a TCP connection, it establishes a SSL connection with the OVSDB server. Thus, it takes one more parameter - an [SslContext](https://netty.io/4.0/api/io/netty/handler/ssl/SslContext.html) object. Example of using a self-signed certificates for the SslContext:
```java
SelfSignedCertificate serverCaCert = new SelfSignedCertificate();  // CA certificate that signs OVSDB server's certifcate
SelfSignedCertificate clientCert = new SelfSignedCertificate();    // Certificate for OVSDB clienet
SslContext sslContext = SslContextBuilder.forClient()
    .keyManager(clientCert.key(), clientCert.cert())               // Client's private key and certificate
    .trustManager(serverCaCert.cert())                             // The client trusts the server's CA cert
    .build();
OvsdbClient ovsdbClient = connector.connectWithSsl("192.168.11.2", 6640, sslContext).join();
```
This is just a demonstration of constructing an SslContext. In reality, the serverCaCert should be the CA cert that signs the OVSDB server's certificate and the clientCert should be the OVSBD client's certificate, which may also be signed by a CA.

<a name="passive"/>

## OvsdbPassiveConnectionListener
This interface can be used to passively listening on a port (typically 6640) for connection from an OVSDB server. And the OVSDB server should actively connection to the port.

<a name="passive-instance"/>

### Get an Instance
This interface contains three methods: `startListening()`, `startListeningWithSsl()` and `stopListening()`. This interface has one implementation: [OvsdbPassiveConnectionListenerImpl](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbPassiveConnectionListenerImpl.java). Its constructor takes an `ScheduledExecutorService` for asynchronous operations. To construct a OvsdbPassiveConnectionListener:
```java
ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor(); 
OvsdbPassiveConnectionListener listener = new OvsdbPassiveConnectionListenerImpl(executorService);
```
<a name="passive-start-listening"/>

### Start Listening
```java
CompletableFuture<Boolean> startListening(int port, ConnectionCallback connectionCallback);
```
`startListening()` method takes a port and a [ConnectionCallback](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/callback/ConnectionCallback.java), which will be notified when a new OVSDB server is connected or when a connected OVSDB server is now disconnected. It returns a CompletableFuture of `Boolean`, which indicates whether this listening is started successfully or not. This call listens for TCP connections from OVSDB servers. It may only be used in testing but not production. An `OvsdbClient` can be retrieved from the `connected()` method in the callback:
```java
ConnectionCallback connectionCallback = new ConnectionCallback() {      // (2)
    public void connected(OvsdbClient ovsdbClient) {
        //...
    }
    public void disconnected(OvsdbClient ovsdbClient) {
        //...
    }
};
listener.startListening(6640, connectionCallback).join();       // (3)
```
<a name="passive-start-listening-ssl"/>

### Start Listening with SSL
```java
CompletableFuture<Boolean> startListeningWithSsl(
    int port, SslContext sslContext, ConnectionCallback connectionCallback
);
```
This method is similar to `startListening()` but instead of listening for TCP connections, it listens for SSL connections from OVSDB servers. Thus, it takes one more parameter - an [SslContext](https://netty.io/4.0/api/io/netty/handler/ssl/SslContext.html) object. Example of using a self-signed certificates for the SslContext:
```java
SelfSignedCertificate serverCert = new SelfSignedCertificate();    // The controller's certificate
SelfSignedCertificate clientCaCert = new SelfSignedCertificate();  // CA certificate that signs OVSDB server's certifcate
SslContext sslContext = SslContextBuilder
    .forServer(serverCert.certificate(), serverCert.privateKey())  // Controller's certificate and private key
    .trustManager(clientCaCert.certificate())                      // Trust the OVSDB servers' CA cert
    .build();
listener.startListeningWithSsl(6640, connectionCallback, sslContext).join();
```
This is just a demonstration of constructing an SslContext. In reality, the clientCaCert should be the CA cert that signs all the OVSDB servers' certificate and the serverCert should be the controller's certificate, which may also be signed by a CA.

Note: Don't confuse the "client" and "server" here. From the SSL point of view, since the controller listens for connections from OVSDB servers, it is a "server" and an OVSDB server which connects to the listener is a "client".

<a name="passive-stop-listening"/>

### Stop Listening
```java
CompletableFuture<Boolean> stopListening(int port);
```
`stopListening()` method stops the listening on the given port. It returns a `CompletableFuture` of `Boolean`, which indicates whether it successfully stops the listening or not.

<a name="ovsdb-client"/>

## OvsdbClient
An `OvsdbClient` object is what you can use to configure an OVSDB server. Thus, the interface contains all RPC methods defined in [RFC 7047 Section 4.1 RPC Methods](https://tools.ietf.org/html/rfc7047#section-4.1). All methods are asynchronous and return a `CompletableFuture` of the result. And they will throw an `OvsdbClientException` if it fails to get the result. There is a configuration timeout for each RPC request. If the response from the OVSDB server doesn't come within the timeout value, the `CompletableFuture` will complete exceptionally with a `TimeoutException`. For how to configure the timeout value, see Configuration section below.

<a name="list-dbs"/>

### List Databases
```java
CompletableFuture<String[]> listDatabases() throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.1 List Databases](https://tools.ietf.org/html/rfc7047#section-4.1.1)

<a name="get-schema"/>

### Get Schema
```java
CompletableFuture<DatabaseSchema> getSchema(String dbName) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.2 Get Schema](https://tools.ietf.org/html/rfc7047#section-4.1.2). It takes a database name and the result is a [`DatabaseSchema`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/schema/DatabaseSchema.java), which is a Java representation of [`<database-schema>`](https://tools.ietf.org/html/rfc7047#section-3.2).

<a name="transact"/>

### Transact
```java
CompletableFuture<OperationResult[]> transact(
    String dbName, List<Operation> operations
) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.3 Transact](https://tools.ietf.org/html/rfc7047#section-4.1.3)

This method takes a database name ad a list of operations in this transaction. [`Operation`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Operation.java) is an abstract class and has the following subclasses: [`Insert`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Insert.java), [`Select`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Select.java), [`Update`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Update.java), [`Mutate`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Mutate.java), [`Delete`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Delete.java), [`Wait`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Wait.java), [`Commit`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Commit.java), [`Abort`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Abort.java), [`Comment`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Comment.java) and [`Assert`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Assert.java).

The `transact` method returns a `List` of [`OperationResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/OperationResult.java), corresponding to the `List` of `Operation` parameter. `OperationResult` is an abstract class and has the following implementations: [`InsertResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/InsertResult.java), [`SelectResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/SelectResult.java), [`UpdateResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/UpdateResult.java), [`EmptyResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/EmptyResult.java) and [`ErrorResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/result/ErrorResult.java).

#### Insert
See [RFC 7047 Section 5.2.1 Insert](https://tools.ietf.org/html/rfc7047#section-5.2.1). Because the "uuid-name" field is optional, the `Insert` class has two constructors:
```java
public Insert(String table, Row row)
public Insert(String table, Row row, String uuidName)
```
But the user can still add a uuid-name with the first constructor. In other words, the following two statements have the same effect:
```java
new Insert(table, row, uuidName);
new Insert(table, row).withUuidName(uuidName);
```

A [`Row`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/notation/Row.java) is a Java representation of [`<row>`](https://tools.ietf.org/html/rfc7047#section-5.1). The constructor takes no parameters because this class provides  builder-style setters for columns in the row. For example:
```java
Row row = new Row()
    .stringColumn("name", "ls1")
    .integerColumn("tunnel_key", 5000);
```

The result of a `Insert` operation can either be a `InsertResult`, which contains the UUID of the inserted row; or an `ErrorResult`, which contains the error and details.

#### Select
See [RFC 7047 Section 5.2.2 Select](https://tools.ietf.org/html/rfc7047#section-5.2.2). `Select` has three constructors: 
```java
public Select(String table)
public Select(String table, List<Condition> where)
public Select(String table, List<Condition> where, List<String> columns)
```
Builder-style setters are provided. For example:
```java
Select select = new Select("Logical_Switch")
    .where("name", Function.EQUALS, "ls1")
    .columns("name", "description", "tunnel_key");
```
The user can also provide a `List` of [`Condition`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/notation/Condition.java) (where) and a `List` of `String` (columns) while constructing the `Select` object. 

The result of an `Insert` operation is a `SelectResult`, which contains a list of selected rows.

#### Update
See [RFC 7047 Section 5.2.3 Update](https://tools.ietf.org/html/rfc7047#section-5.2.3). `Update` has two constructors:
```java
public Update(String table, List<Condition> where, Row row)
public Update(String table, Row row)
```
To construct an `Update` object:
```java
Update update = new Update("Logical_Switch", row)
    .where("name", Function.EQUALS, "ls1");
```
Or pass a `List` of `Condition` to the constructor.

The result of an `Update` operation can either be a `UpdateResult`, which contains the count of the rows updated; or an `ErrorResult`, which contains the error and details.

#### Mutate
See [RFC 7047 Section 5.2.4 Mutate](https://tools.ietf.org/html/rfc7047#section-5.2.4). `Mutate` has two constructors:
```java
public Mutate(String table)
public Mutate(String table, List<Condition> where, List<Mutation> mutations)
```
To construct a `Mutate` object:
```java
Mutate update = new Mutate("Logical_Switch")
    .where("name", Function.EQUALS, "ls1")
    .mutation("tunnel_key", Mutator.SUM, 1);
```
Or pass a `List` of `Condition` and a `List` of [`Mutation`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/notation/Mutation.java) to the constructor.

The result of a `Mutate` operation can either be a `UpdateResult`, which contains the count of the rows mutated; or an `ErrorResult`, which contains the error and details.

#### Delete
See [RFC 7047 Section 5.2.5 Delete](https://tools.ietf.org/html/rfc7047#section-5.2.5). `Delete` has two constructors:
```java
public Delete(String table)
public Delete(String table, List<Condition> where)
```
To construct a `Delete` object:
```java
Delete delete = new Delete("Logical_Switch")
    .where("name", Function.EQUALS, "ls1")
```
Or pass a `List` of `Condition` to the constructor.

The result of a `Delete` operation can either be a `UpdateResult`, which contains the count of the rows deleted; or an `ErrorResult`, which contains the error and details.

#### Wait
See [RFC 7047 Section 5.2.6 Wait](https://tools.ietf.org/html/rfc7047#section-5.2.6). `Wait` has two constructors:
```java
public Wait(
    String table, List<Condition> where,
    List<String> columns, Until until, List<Row> rows
)
public Wait(
    String table, Integer timeout, List<Condition> where,
    List<String> columns, Until until, List<Row> rows
)

The result of a `Wait` operation can either be an `EmptyResult`, which is empty; or an `ErrorResult`, which contains the error and details.

#### Commit
See [RFC 7047 Section 5.2.7 Commit](https://tools.ietf.org/html/rfc7047#section-5.2.7). `Commit` has one constructor:
```java
public Commit(boolean durable)
```

The result of a `Commit` operation can either be an `EmptyResult`, which is empty; or an `ErrorResult`, which contains the error and details.

#### Abort
See [RFC 7047 Section 5.2.8 Abort](https://tools.ietf.org/html/rfc7047#section-5.2.8). `Abort` has one constructor:
```java
public Abort()
```

The result of an `Abort` operation can either be an `EmptyResult`, which is empty; or an `ErrorResult`, which contains the error and details.

#### Comment
See [RFC 7047 Section 5.2.9 Comment](https://tools.ietf.org/html/rfc7047#section-5.2.9). `Comment` has one constructor:
```java
public Comment(String comment)
```

The result of an `Comment` operation is an `EmptyResult`, which is empty.

#### Assert
See [RFC 7047 Section 5.2.10 Assert](https://tools.ietf.org/html/rfc7047#section-5.2.10). `Assert` has one constructor:
```java
public Assert(String lock)
```

The result of a `Assert## ` operation can either be an `EmptyResult`, which is empty; or an `ErrorResult`, which contains the error and details.

<a name="monitor"/>

### Monitor
```java
CompletableFuture<TableUpdates> monitor(
      String dbName, String monitorId, MonitorRequests monitorRequests,
      MonitorCallback monitorCallback
) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.5 Monitor](https://tools.ietf.org/html/rfc7047#section-4.1.5).

The method takes a database name, a unique monitor id, a [`MonitorRequests`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/methods/MonitorRequests.java) and a [`MonitorCallback`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/callback/MonitorCallback.java). The `MonitorCallback` interface has only one method `void update(TableUpdates tableUpdates); `, which will be called when a [`TableUpdates`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/methods/TableUpdates.java) of this monitor comes from the OVSDB server. The result is a `CompletableFuture` that can be used to retrieve the initial `TableUpdates`.

<a name="cancel-monitor"/>

### Monitor Cancellation
```java
CompletableFuture<Void> cancelMonitor(String monitorId) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.7 Monitor Cancellation](https://tools.ietf.org/html/rfc7047#section-4.1.7).

`cancelMonitor()` method takes a `monitorId` that was ever passed to a `monitor()` method.

<a name="lock"/>

### Lock
```java
CompletableFuture<LockResult> lock(
    String lockId, LockCallback lockCallback
) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.7 Lock Operations](https://tools.ietf.org/html/rfc7047#section-4.1.7).

`lock()` method takes a unique lock id and a [`LockCallback`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/callback/LockCallback.java), which will be notified when the lock is locked or is stolen.

This method returns a `CompletableFuture` which can be used to retrieve the [`LockResult`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/methods/LockResult.java).

<a name="steal"/>

### Steal
```java
CompletableFuture<LockResult> steal(
    String lockId, LockCallback lockCallback
) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.7 Lock Operations](https://tools.ietf.org/html/rfc7047#section-4.1.7).

`steal()` method takes a unique lock id and a [`LockCallback`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/callback/LockCallback.java), which will be notified when the lock is again stolen by others.

<a name="unlock"/>

### Unlock
```java
CompletableFuture<Void> unlock(String lockId) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.7 Lock Operations](https://tools.ietf.org/html/rfc7047#section-4.1.7).

`unlock()` method takes a unique lock id.

<a name="get-connection-info"/>

### Get Connection Info
```java
OvsdbConnectionInfo getConnectionInfo();
```
`getConnectionInfo()` method can be used to get the connection information between the OVSDB client and the OVSDB server. [`OvsdbConnectionInfo`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbConnectionInfo.java) contains the following information: local address, local port, remote address, remote port, local certificate and remote certificate.

<a name="shutdown"/>

### Shutdown
```java
void shutdown();
```

`shutdown()` method can be used to shutdown the `OvsdbClient`. It will disconnect the OVSDB client from the OVSDB server. After `shutdown()` is called, this `OvsdbClient` can not be reused.'

<a name="interface-example"/>

## Example
You may checkout the [tests](https://github.com/vmware/ovsdb-client-library/tree/master/ovsdb-client/src/test/java/com/vmware/ovsdb) for more examples.

<a name="configurations"/>

# Configurations
All the configurable parameters are put in the `ovsdb-client.properties` file. All properties have a default value so that the user doesn't have to set them. The properties include:

<a name="channel-read-idle-timeout"/>

## Channel Read Idle Timeout
**Property name**: `channel.read.idle.timeout.sec`.<br> 
**Default value**: `30`. 

If during that many seconds, there is no traffic from the OVSDB server, we an channel read idle event will be raised internally, after which an `echo` message will be sent to the OVSDB server. This property can be used together with [channel.read.idle.max](#channel-read-idle-max).

<a name="channel-read-idle-max"/>

## Channel Read Idle Max Limit
**Property name**: `channel.read.idle.max`.<br>
**Default value**: `3`. 

If the channel read idle event has been raised for more than this limit (continuously), the connection to the OVSDB server will be cut. It can be used together with [channel-read-idle-timeout](#channel-read-idle-timeout).

<a name="rpc-timeout"/>

## RPC Request Timeout
**Property name**: `rpc.timeout.sec`<br>
**Default value**: `60`.

This property means how many seconds do we wait for a response from the OVSDB server before completing the future with a `TimeoutException`. 

<a name="properties-example"/>

## Example
The following is an example of an `ovsdb-client.properties` file.
```java
channel.read.idle.timeout.sec=10
channel.read.idle.max=5
rpc.timeout.sec=30
```