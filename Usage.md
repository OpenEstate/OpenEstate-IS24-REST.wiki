Usage
=====

The following page shows some examples, how to use the library within your application.


Create a client instance
------------------------

In the first step, you need to create a client, that communicates with the Webservice.


**Create the default client:**

```java
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.DefaultClient;

final String WEBSERVICE_URL = AbstractClient.LIVE_API;
final String CONSUMER_KEY = "my consumer key";
final String CONSUMER_SECRET = "my consumer secret";
AbstractClient client = new DefaultClient(
  WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );
```


**Create the client for [Apache HttpComponents 4.2](http://hc.apache.org/httpcomponents-client-4.2.x/):**

```java
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.hc42.HttpComponents42Client;

final String WEBSERVICE_URL = AbstractClient.LIVE_API;
final String CONSUMER_KEY = "my consumer key";
final String CONSUMER_SECRET = "my consumer secret";
AbstractClient client = new HttpComponents42Client(
  WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );
```


**Create the client for [Apache HttpComponents 4.3](http://hc.apache.org/httpcomponents-client-4.3.x/):**

```java
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.hc43.HttpComponents43Client;

final String WEBSERVICE_URL = AbstractClient.LIVE_API;
final String CONSUMER_KEY = "my consumer key";
final String CONSUMER_SECRET = "my consumer secret";
AbstractClient client = new HttpComponents43Client(
  WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );
```


Create access token on first use
--------------------------------

Before the client can connect to an agency account at IS24, the owner of the agency needs to grant access to his data. Therefore an access token must be created on the first connection.

```java
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.DefaultClient;
import org.openestate.is24.restapi.utils.Verification;

final String WEBSERVICE_URL = AbstractClient.LIVE_API;
final String CONSUMER_KEY = "my consumer key";
final String CONSUMER_SECRET = "my consumer secret";
final String CALLBACK_URL = "http://mywebsite.de/is24-callback.php";

AbstractClient client = new DefaultClient(
  WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );

// request a verification from the webservice
Verification v = client.fetchVerification( CALLBACK_URL );
System.out.println( "Visit the following URL to verify access to an agency account at IS24:" );
System.out.println( v.verificationUrl );

```
