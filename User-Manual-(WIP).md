# Interfaces
Three most important interfaces are: [OvsdbActiveConnectionConnector](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbActiveConnectionConnector.java), [OvsdbPassiveConnectionListener](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbPassiveConnectionListener.java) and [OvsdbClient](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbClient.java). 

## OvsdbActiveConnectionConnector
This interface can be used to actively connect to an OVSDB server. And the OVSDB server should passively listen on a port (typically 6640) for the connections.
### Get an Instance
This interface contains two methods: `connect()` and `connectWithSsl()`. This interface has one implementation: [OvsdbActiveConnectionConnectorImpl](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbActiveConnectionConnectorImpl.java). Its constructor takes an `ScheduledExecutorService` for asynchronous operations. To construct a OvsdbActiveConnectionConnector:
```java
ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor(); 
OvsdbActiveConnectionConnector connector = new OvsdbActiveConnectionConnectorImpl(executorService);
```
### connect()
```java
CompletableFuture<OvsdbClient> connect(String ip, int port);
```
`connect()` method takes an IP address and a port. It returns a CompletableFuture of `OvsdbClient`. This call establishes a TCP connection to an OVSDB server on specified ip:port. It may only be used in testing but not production. An `OvsdbClient` can be retrieved from the returned CompletableFuture once the connection is established:
```java
OvsdbClient ovsdbClient = connector.connect("192.168.11.2", 6640).join();
```

### connectWithSsl()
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

## OvsdbPassiveConnectionListener
This interface can be used to passively listening on a port (typically 6640) for connection from an OVSDB server. And the OVSDB server should actively connection to the port.
### Get an Instance
This interface contains three methods: `startListening()`, `startListeningWithSsl()` and `stopListening()`. This interface has one implementation: [OvsdbPassiveConnectionListenerImpl](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbPassiveConnectionListenerImpl.java). Its constructor takes an `ScheduledExecutorService` for asynchronous operations. To construct a OvsdbPassiveConnectionListener:
```java
ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor(); 
OvsdbPassiveConnectionListener listener = new OvsdbPassiveConnectionListenerImpl(executorService);
```
### startListening()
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

### startListeningWithSsl()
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

## OvsdbClient
An `OvsdbClient` object is what you can use to configure an OVSDB server. Thus, the interface contains all RPC methods defined in [RFC 7047 Section 4.1 RPC Methods](https://tools.ietf.org/html/rfc7047#section-4.1). All methods are asynchronous and return a `CompletableFuture` of the result. And they will throw an `OvsdbClientException` if it fails to get the result. There is a configuration timeout for each RPC request. If the response from the OVSDB server doesn't come within the timeout value, the `CompletableFuture` will complete exceptionally with a `TimeoutException`. For how to configure the timeout value, see Configuration section below.

### List Databases
```java
CompletableFuture<String[]> listDatabases() throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.1 List Databases](https://tools.ietf.org/html/rfc7047#section-4.1.1)

### Get Schema
```java
CompletableFuture<DatabaseSchema> getSchema(String dbName) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.2 Get Schema](https://tools.ietf.org/html/rfc7047#section-4.1.2). It takes a database name and the result is a [`DatabaseSchema`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/schema/DatabaseSchema.java), which is a Java representation of [`<database-schema>`](https://tools.ietf.org/html/rfc7047#section-3.2).

### Transact
```java
CompletableFuture<OperationResult[]> transact(
    String dbName, List<Operation> operations
) throws OvsdbClientException;
```
See [RFC 7047 Section 4.1.3 Transact](https://tools.ietf.org/html/rfc7047#section-4.1.3)

This method takes a database name ad a list of operations in this transaction. `Operation` is an abstract class and has the following subclasses: [`Insert`](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/protocol/operation/Insert.java), `Select`, `Update`, `Mutate`, `Delete`, `Wait`, `Commit`, `Abort`, `Comment` and `Abort`.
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
