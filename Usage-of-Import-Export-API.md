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
import org.openestate.is24.restapi.utils.XmlUtils;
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
        throw new RuntimeException( "Communication failed!", ex );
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
import org.openestate.is24.restapi.utils.XmlUtils;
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
      throw new RuntimeException( "Communication failed!", ex );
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
      throw new RuntimeException( "Communication failed!", ex );
    }
  }
}
```
(extracted from [ExportRealEstateExample.java](https://github.com/OpenEstate/OpenEstate-IS24-REST/blob/develop/OpenEstate-IS24-REST-examples/src/main/java/org/openestate/is24/restapi/examples/ExportRealEstateExample.java))


Import a real estate
--------------------

```java
package org.openestate.is24.restapi.examples;

import java.io.IOException;
import javax.xml.bind.JAXBException;
import oauth.signpost.exception.OAuthException;
import org.openestate.is24.restapi.AbstractClient;
import org.openestate.is24.restapi.DefaultClient;
import org.openestate.is24.restapi.ImportExport;
import org.openestate.is24.restapi.utils.RequestFailedException;
import org.openestate.is24.restapi.utils.Resource;
import org.openestate.is24.restapi.xml.common.BuildingEnergyRatingType;
import org.openestate.is24.restapi.xml.common.BuildingType;
import org.openestate.is24.restapi.xml.common.ConstructionPhaseType;
import org.openestate.is24.restapi.xml.common.Currency;
import org.openestate.is24.restapi.xml.common.HeatingTypeEnev2014;
import org.openestate.is24.restapi.xml.common.InteriorQuality;
import org.openestate.is24.restapi.xml.common.MarketingType;
import org.openestate.is24.restapi.xml.common.Messages;
import org.openestate.is24.restapi.xml.common.PriceIntervalType;
import org.openestate.is24.restapi.xml.common.RealEstateCondition;
import org.openestate.is24.restapi.xml.common.YesNoNotApplicableType;
import org.openestate.is24.restapi.xml.common.YesNotApplicableType;
import org.openestate.is24.restapi.xml.realestates.HouseBuy;

public class ImportRealEstateExample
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

    // create a real estate object
    final org.openestate.is24.restapi.xml.common.ObjectFactory commonFactory =
      new org.openestate.is24.restapi.xml.common.ObjectFactory();
    final org.openestate.is24.restapi.xml.realestates.ObjectFactory realEstatesFactory =
      new org.openestate.is24.restapi.xml.realestates.ObjectFactory();

    // in this case we're creating a house for purchase
    HouseBuy object = realEstatesFactory.createHouseBuy();
    object.setExternalId( "123" );
    object.setGroupNumber( 1 );

    // set object's address
    object.setShowAddress( true );
    object.setAddress( commonFactory.createWgs84Address() );
    object.getAddress().setStreet( "Friedrichstraße" );
    object.getAddress().setHouseNumber( "123" );
    object.getAddress().setPostcode( "12345" );
    object.getAddress().setCity( "Berlin" );
    object.getAddress().setQuarter( "Mitte" );
    object.getAddress().setPreciseHouseNumber( true );
    object.getAddress().setWgs84Coordinate( commonFactory.createWgs84Coordinate() );
    object.getAddress().getWgs84Coordinate().setLatitude( 52.519444d );
    object.getAddress().getWgs84Coordinate().setLongitude( 13.406667d );

    // set object's notes
    object.setTitle( "a descriptive title for the object" );
    object.setFurnishingNote( "somes notes about furnishing" );
    object.setLocationNote( "somes notes about the location" );
    object.setOtherNote( "somes more notes" );

    // set price attributes
    object.setPrice( commonFactory.createPrice() );
    object.getPrice().setCurrency( Currency.EUR );
    object.getPrice().setMarketingType( MarketingType.PURCHASE );
    object.getPrice().setPriceIntervalType( PriceIntervalType.ONE_TIME_CHARGE );
    object.getPrice().setValue( 749999.99d );

    // set courtage attributes
    object.setCourtage( commonFactory.createCourtageInfo() );
    object.getCourtage().setCourtage( "74999,99 EUR" );
    object.getCourtage().setCourtageNote( "10% of the purchase price" );
    object.getCourtage().setHasCourtage( YesNoNotApplicableType.YES );

    // set contact attributes
    object.setContact( realEstatesFactory.createRealEstateContact() );
    object.getContact().setExternalId( "mycontact-123" );

    // set some more attributes
    object.setBuildingEnergyRatingType( BuildingEnergyRatingType.NO_INFORMATION );
    object.setBuildingType( BuildingType.MULTI_FAMILY_HOUSE );
    object.setCellar( YesNotApplicableType.YES );
    object.setCondition( RealEstateCondition.FIRST_TIME_USE_AFTER_REFURBISHMENT );
    object.setConstructionPhase( ConstructionPhaseType.NO_INFORMATION );
    object.setConstructionYear( 1973 );
    object.setFreeFrom( "from now on" );
    object.setGuestToilet( YesNotApplicableType.YES );
    object.setHandicappedAccessible( YesNotApplicableType.NOT_APPLICABLE );
    object.setHeatingTypeEnev2014( HeatingTypeEnev2014.SOLAR_HEATING );
    object.setInteriorQuality( InteriorQuality.LUXURY );
    object.setLastRefurbishment( 1995 );
    object.setListed( YesNotApplicableType.YES );
    object.setLivingSpace( 123.45d );
    object.setNumberOfBathRooms( 2 );
    object.setNumberOfBedRooms( 2 );
    object.setNumberOfFloors( 3 );
    object.setNumberOfParkingSpaces( 5 );
    object.setNumberOfRooms( 6d );
    object.setParkingSpacePrice( 423d );
    object.setPlotArea( 456.78d );
    object.setRentalIncome( 54223.41d );
    object.setRented( YesNotApplicableType.YES );
    object.setSummerResidencePractical( YesNotApplicableType.YES );
    object.setUsableFloorSpace( 456.78d );

    try
    {
      // send as new object to IS24
      System.out.println( "Send as new object to IS24" );
      Messages messages = ImportExport.RealEstateService.post( client, object );
      Resource createdResource = Resource.getCreatedResource( messages );
      long is24ObjectId = createdResource.id;
      System.out.println( "Object was created with IS24-ID #" + is24ObjectId );

      // update object at IS24
      System.out.println( "Send again as update to IS24" );
      ImportExport.RealEstateService.putByIs24Id( client, object, is24ObjectId );

      // remove object from IS24
      System.out.println( "Remove object from IS24" );
      ImportExport.RealEstateService.deleteByIs24Id( client, is24ObjectId );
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
      throw new RuntimeException( "Communication failed!", ex );
    }
  }
}
```
(extracted from [ImportRealEstateExample.java](https://github.com/OpenEstate/OpenEstate-IS24-REST/blob/develop/OpenEstate-IS24-REST-examples/src/main/java/org/openestate/is24/restapi/examples/ImportRealEstateExample.java))