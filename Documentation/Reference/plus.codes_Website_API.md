# <https://plus.codes> API Developer's Guide

### Table of Contents
- [https://plus.codes API Developer's Guide](#httpspluscodes-api-developers-guide)
    - [Table of Contents](#table-of-contents)
  - [History](#history)
  - [Functionality](#functionality)
  - [API Request Format](#api-request-format)
  - [Example Requests (no Google API key)](#example-requests-no-google-api-key)
  - [Example Requests (with Google API key)](#example-requests-with-google-api-key)
  - [JSON Response Format](#json-response-format)
    - [Locality Requests](#locality-requests)
  - [API Keys](#api-keys)
    - [Obtaining A Google API Key](#obtaining-a-google-api-key)
    - [Securing Your API Key](#securing-your-api-key)
    - [Securing Your API Key With An HTTP Referrer](#securing-your-api-key-with-an-http-referrer)
      - [Allowing Multiple Referrers](#allowing-multiple-referrers)
  - [Migrating from API keys](#migrating-from-api-keys)

> This API is *experimental*.
As of December 2016, we are soliciting feedback on the functionality, in order to inform proposals to geocoding API providers such as Google.
You can discuss the API in the [public mailing list](https://groups.google.com/forum/#!forum/open-location-code) or create an issue in the [issue tracker](https://github.com/google/open-location-code/issues/new?labels=api&assignee=drinckes).

> If the API needs to be turned off, or there are other important messages, they will be returned in the JSON result in the field `error_message`, described on this page, or sent to the [mailing list](https://groups.google.com/forum/#!forum/open-location-code).

> Feb/March 2017: Google API keys are required for the generation of short codes and searching by address.
See the [API Keys](#api-keys) section and the `key` parameter.

> October 2018: v2 of the API is launched that returns the same localities that are displayed in Google Maps.
A side effect of this update is that the API should be slightly faster, and if API keys are used, the cost should be reduced.

> December 2026: Support for Google API keys (the `key` and `ekey` parameters, and the `encryptkey` method) is deprecated and will end on **2027-02-05**.
Until then everything keeps working as before. After that date, only latitude/longitude and global code conversions will be supported, without a key. See [Migrating from API keys](#migrating-from-api-keys). 

## History

*  December 2016. v1 of API launched
*  October 2018. v2 of API launched and made default.
*  December 2026. Support for API keys (`key`, `ekey`, `encryptkey`) deprecated; it ends on 2027-02-05.

## Functionality

The API provides the following functions:

*  Conversion of a latitude and longitude to a Plus Code (including the bounding box and the center);
*  Conversion of a Plus Code to the bounding box and center.

Additionally, if a Google API key is provided, it can use the [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/intro) to:

*  Include short codes and localities in the returned Plus Code (such as "WF8Q+WF Praia, Cape Verde" for "796RWF8Q+WF");
*  Handle converting from a street address or business name to the Plus Code;
*  Handle converting a short code and locality to the global code and coordinates.

> **Deprecated:** The functions that use the Google Geocoding API require an API key and will stop working on **2027-02-05**. See [Migrating from API keys](#migrating-from-api-keys).

The results are provided in JSON format.
The API is loosely modeled on the [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/intro).

## API Request Format

A Plus Codes API request takes the following form:

`https://plus.codes/api?parameters`

**Note**: URLs must be [properly encoded](https://developers.google.com/maps/web-services/overview#BuildingURLs) (specifically, `+` characters must be encoded to `%2B`).

**Required parameter:**

* `address` — The address to encode.
  This can be any of the following:
  * A latitude/longitude
  * A global code
  * A street address (requires an API key; deprecated)
  * A local code and locality (requires an API key; deprecated)
  * ~~A local code and latitude/longitude~~ (Deprecated in v2 of the API)

**Recommended parameters:**

* `email` — Provide an email address that can be used to contact you.
* `language` — The language in which to return results.
  This won't affect the global code, but it will affect the names of any features generated, as well as the address used for the local code.
 * If `language` is not supplied, results will be provided in English.

**Deprecated parameters** (stop working on 2027-02-05, see [Migrating from API keys](#migrating-from-api-keys)):

* `key` — A Google API key.
  See [API Keys](#api-keys).
* `ekey` — An encrypted Google API key. See [Securing Your API Key](#securing-your-api-key).

## Example Requests (no Google API key)

The following two requests show how to convert a latitude and longitude to a code, or how to get the geometry of a global code:

*  https://plus.codes/api?address=14.917313,-23.511313&email=YOUR_EMAIL_HERE
*  https://plus.codes/api?address=796RWF8Q%2BWF&email=YOUR_EMAIL_HERE

Both of these requests will return the global code, it's geometry, and the center:

```javascript
{
  "plus_code": {
    "global_code": "796RWF8Q+WF",
    "geometry": {
      "bounds": {
        "northeast": {
          "lat": 14.917375000000007,
          "lng": -23.511250000000018
        },
        "southwest": {
          "lat": 14.91725000000001,
          "lng": -23.511375000000015
        }
      },
      "location": {
        "lat": 14.917312500000008,
        "lng": -23.511312500000017
      }
    },
  },
  "status": "OK"
}
```

## Example Requests (with Google API key)

> **Deprecated:** Requests that use a Google API key (`key` or `ekey`) will stop working on **2027-02-05**. Until then, their responses also include a deprecation notice in `error_message` and in the `Deprecation` and `Link` HTTP headers. See [Migrating from API keys](#migrating-from-api-keys).

Here are some example requests.
You must include your Google API key in the request for these to work fully:

*  https://plus.codes/api?address=14.917313,-23.511313&ekey=YOUR_ENCRYPTED_KEY&email=YOUR_EMAIL_HERE
*  https://plus.codes/api?address=796RWF8Q%2BWF&ekey=YOUR_ENCRYPTED_KEY&email=YOUR_EMAIL_HERE
*  https://plus.codes/api?address=WF8Q%2BWF%20Praia%20Cape%20Verde&ekey=YOUR_ENCRYPTED_KEY&email=YOUR_EMAIL_HERE

These requests would all return:

```javascript
{
  "plus_code": {
    "global_code": "796RWF8Q+WF",
    "geometry": {
      "bounds": {
        "northeast": {
          "lat": 14.917375000000007,
          "lng": -23.511250000000018
        },
        "southwest": {
          "lat": 14.91725000000001,
          "lng": -23.511375000000015
        }
      },
      "location": {
        "lat": 14.917312500000008,
        "lng": -23.511312500000017
      }
    },
    "local_code": "WF8Q+WF",
    "locality": {
      "local_address": "Praia, Cape Verde"
    },
  },
  "status": "OK"
}
```

## JSON Response Format

The JSON response contains two root elements:

*  `"status"` contains metadata on the request.
   Other status values are documented [here](https://developers.google.com/maps/documentation/geocoding/intro#StatusCodes).
*  `"plus_code"` contains the Plus Code information for the location specified in `address`.

> There may be an additional `error_message` field within the response object.
> This may contain additional background information for the status code.
> For requests that use an API key, it also contains the deprecation notice described in [Migrating from API keys](#migrating-from-api-keys).


The `plus_code` structure has the following fields:
*  `global_code` gives the global code for the latitude/longitude
*  `bounds` provides the bounding box of the code, with the north east and south west coordinates
*  `location` provides the centre of the bounding box.

If a locality feature near enough and large enough to be used to shorten the code was found, the following fields will also be returned:
*  `local_code` gives the local code relative to the locality
*  `locality` provides the name of the locality using `local_address`.

If an API key (`key` or `ekey`) is not provided the following fields will not be returned:
*  `local_code`
*  `locality`
*  `local_address`

### Locality Requests

> **Deprecated:** Locality requests require an API key and will stop working on **2027-02-05**.

The `address` parameter may match a large feature, such as:

```
https://plus.codes/api?address=Paris&ekey=YOUR_ENCRYPTED_KEY&email=YOUR_EMAIL_HERE
```

In this case, the returned code may not have full precision.
This is because for large features, the returned code will be the **largest** code that fits entirely **within** the bounding box of the feature:

```javascript
{
  "plus_code": {
    "global_code": "8FW4V900+",
    "geometry": {
      "bounds": {
        "northeast": {
          "lat": 48.900000000000006,
          "lng": 2.4000000000000057
        },
        "southwest": {
          "lat": 48.849999999999994,
          "lng": 2.3499999999999943
        }
      },
      "location": {
        "lat": 48.875,
        "lng": 2.375
      }
    }
  },
  "status": "OK"
}
```

## API Keys

> **Deprecated:** Everything in this section (the `key` and `ekey` parameters and the `encryptkey` method) is deprecated and will stop working on **2027-02-05**. Do not use it in new integrations. See [Migrating from API keys](#migrating-from-api-keys).

### Obtaining A Google API Key
To search for addresses, return addresses, and return short codes and localities, the Plus Codes API uses the [Google Maps Geocoding API](https://developers.google.com/maps/documentation/geocoding/intro).
If you want to be able to:
*  search by address,
*  search by short codes with localities,
*  or have short codes and localities included in responses

you *must* provide a Google API key in your request.
To obtain a Google API key refer [here](https://developers.google.com/maps/documentation/geocoding/start#get-a-key).

Important:
*  The API key *must* have the Google Maps Geocoding API enabled
*  The API key *must* not have any restrictions (referrer, IP address). (This is because it is used to call the web service API, which does not allow restrictions on the key.)

Once you have your API key, you can specify it in requests using the `key` parameter, but you should read the next two sections on securing your key.

### Securing Your API Key

Google API keys have a free daily quota allowance.
If other people obtain your key, they can make requests to any API that is enabled for that key, consuming your free quota, and if you have billing enabled, can incur charges.

The normal way of securing API keys is setting restrictions on the host that can use it to call Google APIs.
These methods won't work here, because the calls to the Google API are being done from the Plus Codes server.

Instead, you can encrypt your Google API key, and use the encrypted value in the requests to the Plus Codes API.
The Plus Codes server will decrypt the key and use the decrypted value to make the calls to Google.

If anyone obtains your encrypted API key, they cannot use it to make direct requests to any Google API. (They can still use it to make requests to the Plus Codes API, see the next section for a solution.)

For example, to protect the Google API key `my_google_api_key`, encrypt it like this:

```
https://plus.codes/api?encryptkey=my_google_api_key
```

The Plus Codes API will respond with:

```javascript
{
  "encryption_message": "Provide the key in the key= parameter in your requests",
  "key": "8Kr54rKYBj8l8DcTxRj7NkvG%2Fe%2FlwvEU%2F4M41bPX3Zmm%2FZX7XoZlsg%3D%3D",
  "status": "OK"
}
```

### Securing Your API Key With An HTTP Referrer

For extra security, you can encrypt a hostname with the key.
When the Plus Codes server decrypts the key, it checks that the HTTP referrer matches the encrypted hostname.
This prevents the encrypted key from being used from another host.

For example, to protect the Google API key `my_google_api_key`, and require the HTTP referrer host to be `openlocationcode.com`, encrypt it like this:

```
https://plus.codes/api?referer=openlocationcode.com&encryptkey=my_google_api_key
```

The Plus Codes API will respond with:

```javascript
{
  "encryption_message": "Provide the key in the key= parameter in your requests",
  "key": "Nn%2BzIy2LOz7sptIe4tkONei3xfO7MUPSyYdoNanqv%2F1wgDaGvUryUDt8EPXRS4xzP%2F0b04b3J6%2BzFeeu",
  "status": "OK"
}
```

#### Allowing Multiple Referrers

If you need to use the same encrypted key from multiple different hosts, say `example1.com` and `example2.com`, include the hosts in the referer like this:

```
https://plus.codes/key?referer=example1.com|example2.com&key=my_google_api_key
```

## Migrating from API keys

### What is changing

- Support for Google API keys on this API is deprecated and will end on **2027-02-05**. This covers the `key` and `ekey` parameters and the `encryptkey` method.
- **Until then, nothing changes:** requests that send `key` or `ekey` keep working as before, with the same `status` and results. Responses include a deprecation notice in the `error_message` field and in the `Deprecation` and `Link` HTTP headers.
- **After 2027-02-05,** the API will no longer use API keys. Short codes, localities and address search will not be available.

### What keeps working

- Converting a latitude/longitude to a global plus code, and decoding a global plus code, **without an API key**.

### How to migrate

The Google Maps Platform APIs return plus codes directly:

- **From a server:** use the [Geocoding API v4](https://developers.google.com/maps/documentation/geocoding/geocoding-v4-overview).
    - Address: `https://geocode.googleapis.com/v4/geocode/address/ADDRESS?key=YOUR_API_KEY`
    - Latitude/longitude: `https://geocode.googleapis.com/v4/geocode/location/LAT,LNG?key=YOUR_API_KEY`
- **From a web page:** use the [Maps JavaScript API Geocoder](https://developers.google.com/maps/documentation/javascript/geocoding). The Geocoding API v4 is designed for server-to-server use and should not be called directly from a browser.

Before you use your new key, follow the steps in [Secure your API key](#secure-your-api-key).

### Response field mapping

| Plus codes API | Geocoding API v4, latitude/longitude lookup (`geocode/location`) | Geocoding API v4, address lookup (`geocode/address`) |
|---|---|---|
| `plus_code.global_code` | Top-level `plusCode.globalCode` | `results[0].plusCode.globalCode` |
| `plus_code.local_code` + `plus_code.locality.local_address` | Top-level `plusCode.compoundCode` (e.g. `CWC8+W7 Mountain View, CA`) | `results[0].plusCode.compoundCode` |
| `plus_code.geometry.bounds` and `plus_code.geometry.location` (the plus code's area and centre) | Not returned. Compute them with `decode()` from the [Open Location Code library](https://github.com/google/open-location-code) | Not returned (`location` and `viewport` describe the place). Compute them with `decode()` |

Notes:

- For a latitude/longitude lookup, use the top-level `plusCode`: it is the plus code for the coordinates you sent. `results[0].plusCode` belongs to the nearest matched place and can be a different code. In the Maps JavaScript API, the top-level `plus_code` is available when you use the Promise returned by `geocode()`, not the callback.
- Not every result includes a plus code. In remote locations, only `globalCode` may be returned.
- Google recommends not parsing `compoundCode` programmatically. To get a short code, use the Open Location Code library's `shorten()` with a reference location.

### Secure your API key

API keys used with this API, in either the `key` or the `ekey` parameter, could not have application restrictions, because requests to the Geocoding API were sent from the plus codes server rather than from your application. An unrestricted key can be used by anyone who obtains it, and that usage is billed to your Google Cloud project.

When you migrate, replace the old key:

- **Do not reuse the key that you used with this API.** It could not have restrictions and was sent to the plus codes server in request URLs, so it may already be exposed. Create a new key instead.
- **Delete the old key** as soon as your integration no longer calls this API. See [Delete unused API keys](https://developers.google.com/maps/api-security-best-practices#deleting-unused-apikeys).

Protect the new key as follows.

#### From a server (Geocoding API v4)

1. Enable the Geocoding API and create a new key. See [Set up the Geocoding API v4](https://developers.google.com/maps/documentation/geocoding/get-api-key-v4).
2. Restrict the key to the Geocoding API only. See [Apply API key restrictions](https://developers.google.com/maps/documentation/geocoding/get-api-key-v4#restrict-key).
3. Set a per-user quota for the Geocoding API. See [Limiting requests per user](https://docs.cloud.google.com/apis/docs/capping-api-usage#limiting_requests_per_user).
4. Set up budget alerts. See [Create a budget](https://docs.cloud.google.com/billing/docs/how-to/budgets#steps-to-create-budget).
5. If your servers have fixed IP addresses, also restrict the key to those IP addresses. See [Application restrictions](https://developers.google.com/maps/api-security-best-practices#application-restriction).

#### From a web page (Maps JavaScript API)

1. Enable the Maps JavaScript API and the Geocoding API, and create a new key. See [Set up the Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/get-api-key) and [Geocoding service: Get started](https://developers.google.com/maps/documentation/javascript/geocoding#GetStarted).
2. Restrict the key to the Maps JavaScript API and the Geocoding API. See [Recommended API restrictions](https://developers.google.com/maps/api-security-best-practices#rec-api-restriction).
3. Restrict the key to your websites (HTTP referrers). See [Application restrictions](https://developers.google.com/maps/api-security-best-practices#application-restriction).
4. Set a per-user quota for the Geocoding API. See [Limiting requests per user](https://docs.cloud.google.com/apis/docs/capping-api-usage#limiting_requests_per_user).
5. Set up budget alerts. See [Create a budget](https://docs.cloud.google.com/billing/docs/how-to/budgets#steps-to-create-budget).

In both cases, delete the old key once you no longer use this API. For more information, see [Google Maps Platform security guidance](https://developers.google.com/maps/api-security-best-practices).
