# Interfaces
Three most important interfaces are: [OvsdbActiveConnectionConnector](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbActiveConnectionConnector.java), [OvsdbPassiveConnectionListener](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbPassiveConnectionListener.java) and [OvsdbClient](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/OvsdbClient.java). 

## OvsdbActiveConnectionConnector
### Get an Instance
This interface contains two methods: `connect()` and `connectWithSsl()`. This interface has one implementation: [OvsdbActiveConnectionConnectorImpl](https://github.com/vmware/ovsdb-client-library/blob/master/ovsdb-client/src/main/java/com/vmware/ovsdb/service/impl/OvsdbActiveConnectionConnectorImpl.java). Its constructor takes an ScheduledExecutorService for asynchronous operations. To construct a OvsdbActiveConnectionConnector:
```java
ScheduledExecutorService executorService = Executors.newSingleThreadScheduledExecutor(); 
OvsdbActiveConnectionConnector connector = new OvsdbActiveConnectionConnectorImpl(executorService);
```
### connect
```java
CompletableFuture<OvsdbClient> connect(String ip, int port);
```
`connect()` method takes an IP address and a port. It returns a CompletableFuture of OvsdbClient. This call establishes a TCP connection to an OVSDB server on specified ip:port. It may only be used in testing but not production. An OvsdbClient can be retrieved from the returned CompletableFuture once the connection is established:
```java
OvsdbClient ovsdbClient = connector.connect("192.168.11.2", 6640).join();
```

### connectWithSsl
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
This is just a demonstration of constructing an SslContext. In reality, the serverCaCert should be the CA cert that signs the OVSDB server's certificate and the clientCert should be the OVSBD client's certificate, which may also be signed by some CA.

