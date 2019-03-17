To secure the connection between the servers, and the clients casting votes, we implemented HTTPS SSL connections.
This is done using a `ServerConnector` with a HTTPS `SslContextFactory`, and a `HttpConfiguration`. We've also created a self-signed certificate by running `keytool -keystore -alias evhe -keyalg RSA -keysize 2048`, outputting a _keystore.jks_ file, which we store in _/certs/_.

In order for testing on localhost, we added the following code

`HttpsURLConnection.setDefaultHostnameVerifier((hostname, sslSession) -> hostname.equals("localhost"))`

For our client and public server to be able to talk to the key server, they use an `SSLContext` with a `TrustManagerFactory` loading our certificate. The SSLContext is then added to the JerseyClientBuilder. 