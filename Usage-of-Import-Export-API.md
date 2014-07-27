Usage of the Import/Export-API
==============================

The following page shows some examples, how to use the [Import/Export-API](http://api.immobilienscout24.de/our-apis/import-export.html). Beforehand you should take a look at the [[general examples|Usage-in-General]].


Export a list of real estates
-----------------------------

```java
package org.openestate.is24.restapi.examples;

import java.io.IOException;
import javax.xml.bind.JAXBException;
import oauth.signpost.exception.OAuthException;
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.DefaultClient;
import org.openestate.is24.restapi.ImportExport;
import org.openestate.is24.restapi.utils.RequestFailedException;
import org.openestate.is24.restapi.xml.XmlUtils;
import org.openestate.is24.restapi.xml.offerlistelement.OfferRealEstateForList;
import org.openestate.is24.restapi.xml.realestates.RealEstates;

public class ExportRealEstatesExample
{
  final static String WEBSERVICE_URL = AbstractClient.LIVE_API;
  final static String CONSUMER_KEY = "my consumer key";
  final static String CONSUMER_SECRET = "my consumer secret";
  final static String ACCESS_KEY = "user's access key";
  final static String ACCESS_SECRET = "user's access secret";

  public static void main( String[] args )
  {
    AbstractClient client = new DefaultClient(
      WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );

    // authorize at the webservice with the access token
    try
    {
      client.authorize( ACCESS_KEY, ACCESS_SECRET );
    }
    catch (OAuthException ex)
    {
      throw new RuntimeException( "Authorization failed!", ex );
    }

    // get list of real estates for a certain agent
    int page = 0;
    RealEstates result = null;
    do
    {
      page++;
      try
      {
        result = ImportExport.RealEstateService.getAll( client, null, null, 10, 0, true );
        for (OfferRealEstateForList object : result.getRealEstateList().getRealEstateElement())
        {
          String xml = XmlUtils.marshal( object, "UTF-8", true );
          System.out.println( "object #" + object.getId() + "" );
          System.out.println( "title '" + object.getTitle() +  "'" );
          System.out.println( xml );
          System.out.println( "------------------" );
        }
      }
      catch (RequestFailedException ex)
      {
        throw new RuntimeException( "Request failed with "
          + "'" + ex.statusMessage+"' (" + ex.statusCode + ")!", ex );
      }
      catch (OAuthException ex)
      {
        throw new RuntimeException( "Authorization failed!", ex );
      }
      catch (JAXBException ex)
      {
        throw new RuntimeException( "XML processing failed!", ex );
      }
      catch (IOException ex)
      {
        throw new RuntimeException( "Can't get object list!", ex );
      }
    }
    while (result.getPaging().getNumberOfPages()>page);
  }
}
```
(extracted from [ExportRealEstatesExample.java](https://github.com/OpenEstate/OpenEstate-IS24-REST/blob/develop/OpenEstate-IS24-REST-examples/src/main/java/org/openestate/is24/restapi/examples/ExportRealEstatesExample.java))


Export a single real estate
---------------------------

```java
package org.openestate.is24.restapi.examples;

import java.io.IOException;
import javax.xml.bind.JAXBException;
import oauth.signpost.exception.OAuthException;
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.DefaultClient;
import org.openestate.is24.restapi.ImportExport;
import org.openestate.is24.restapi.utils.RequestFailedException;
import org.openestate.is24.restapi.xml.XmlUtils;
import org.openestate.is24.restapi.xml.realestates.RealEstate;

public class ExportRealEstateExample
{
  final static String WEBSERVICE_URL = AbstractClient.LIVE_API;
  final static String CONSUMER_KEY = "my consumer key";
  final static String CONSUMER_SECRET = "my consumer secret";
  final static String ACCESS_KEY = "user's access key";
  final static String ACCESS_SECRET = "user's access secret";
  final static long is24ObjectId = 123;
  final static String externalObjectId = "123";

  public static void main( String[] args )
  {
    AbstractClient client = new DefaultClient(
      WEBSERVICE_URL, CONSUMER_KEY, CONSUMER_SECRET );

    // authorize at the webservice with the access token
    try
    {
      client.authorize( ACCESS_KEY, ACCESS_SECRET );
    }
    catch (OAuthException ex)
    {
      throw new RuntimeException( "Authorization failed!", ex );
    }

    // get a single real estate object, by the internal ID of IS24
    try
    {
      System.out.println( "------------------" );
      System.out.println( "Get object with IS24-ID " + is24ObjectId );
      RealEstate object = ImportExport.RealEstateService.getByIs24Id( client, is24ObjectId );
      if (object==null)
      {
        System.out.println( "Can't find object for IS24-ID " + is24ObjectId + "!" );
      }
      else
      {
          String xml = XmlUtils.marshal( object, "UTF-8", true );
          System.out.println( "title '" + object.getTitle() +  "'" );
          System.out.println( xml );
      }
    }
    catch (RequestFailedException ex)
    {
      throw new RuntimeException( "Request failed with "
        + "'" + ex.statusMessage+"' (" + ex.statusCode + ")!", ex );
    }
    catch (OAuthException ex)
    {
      throw new RuntimeException( "Authorization failed!", ex );
    }
    catch (JAXBException ex)
    {
      throw new RuntimeException( "XML processing failed!", ex );
    }
    catch (IOException ex)
    {
      throw new RuntimeException( "Can't get object list!", ex );
    }

    // get a single real estate object, by the external ID of the user / software
    try
    {
      System.out.println( "------------------" );
      System.out.println( "Get object with external ID " + externalObjectId );
      RealEstate object = ImportExport.RealEstateService.getByExternalId( client, externalObjectId );
      if (object==null)
      {
        System.out.println( "Can't find object for external ID " + externalObjectId + "!" );
      }
      else
      {
          String xml = XmlUtils.marshal( object, "UTF-8", true );
          System.out.println( "title '" + object.getTitle() +  "'" );
          System.out.println( xml );
      }
    }
    catch (RequestFailedException ex)
    {
      throw new RuntimeException( "Request failed with "
        + "'" + ex.statusMessage+"' (" + ex.statusCode + ")!", ex );
    }
    catch (OAuthException ex)
    {
      throw new RuntimeException( "Authorization failed!", ex );
    }
    catch (JAXBException ex)
    {
      throw new RuntimeException( "XML processing failed!", ex );
    }
    catch (IOException ex)
    {
      throw new RuntimeException( "Can't get object list!", ex );
    }
  }
}
```
(extracted from [ExportRealEstateExample.java](https://github.com/OpenEstate/OpenEstate-IS24-REST/blob/develop/OpenEstate-IS24-REST-examples/src/main/java/org/openestate/is24/restapi/examples/ExportRealEstateExample.java))