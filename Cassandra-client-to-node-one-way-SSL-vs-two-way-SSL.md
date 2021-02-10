When you implement client-to-node SSL and enable require_client_auth you are enabling what is known as Two Way SSL. Instead of the Cassandra client simply verifying the identity of the server, the server also verifies the certificate used by the client. This doc One Way and Two Way SSL and TLS (Peeples K. 2015) has a good description of this process:

### Two-way SSL :

 Two-way SSL  authentication is also referred to as client or mutual authentication because the application acting as an SSL client presents its certificate to the SSL server after the SSL server authenticates itself to the SSL client.

Establishing the encrypted channel using certificate-based 2-Way SSL involves: Two Way SSL

![Alt Text](https://i.stack.imgur.com/5AvqV.gif )



1. A client requests access to a protected resource.
1. The server presents its certificate to the client.
1. The client verifies the server’s certificate.
1. If successful, the client sends its certificate to the server.
1. The server verifies the client’s credentials.
1. If successful, the server grants access to the protected resource requested by the client.


The advantage of Two Way SSL would be in knowing that the Cassandra nodes will not allow a connection from an unknown client certificate.
On the other hand, with One Way SSL the client only verifies the server's certificate (from the same doc).


### One Way SSL
![Alt Text](https://i.stack.imgur.com/kz2cG.gif )


One-way authentication requires a TrustStore containing a signed, trusted SSL certificate for verifying the identity of the server. You can create a TrustStore and configure the driver to use it. If you do not configure the driver to use a specific TrustStore, then the driver uses the TrustStore named jssecacerts. If jssecacerts is not available, then the driver uses cacerts instead.

You provide this information to the driver in the connection URL. For more information about the syntax of the connection URL, see Building the Connection URL.

To configure one-way SSL authentication:

1. If you are not using one of the default Java TrustStores, then configure the driver to access your TrustStore:
    - Set the SSLTruststorePath property to the full path of the TrustStore.
    - Set the SSLTruststorePwd property to your password for accessing the TrustStore.
1. Set the SSLMode property to 1.
1. Set the UseSslIdentityCheck property to 1.


IMO, one Way SSL still offers a decent degree of security. The dev team will need to present a cert which validates up through the same CA (certificate authority) as the cert from the Cassandra nodes. Two Way SSL might be useful in a large org, helping to keep out connections from applications that have not first talked with your team.

### Connect to cassandra:

- https://github.com/wise-coders/cassandra-jdbc-driver
- https://docs.apigee.com/api-platform/system-administration/about-ssl#:~:text=One%2Dway%20TLS%2FSSL,-The%20following%20figure&text=In%20a%20one%2Dway%20TLS,contains%20the%20server's%20private%20key.
- https://www.simba.com/products/Cassandra/doc/JDBC_InstallGuide/content/jdbc/ca/ssl/intro.htm