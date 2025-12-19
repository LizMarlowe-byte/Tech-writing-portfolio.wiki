:warning: **DISCLAIMER**  
This API guide is based on a real commercial API and was created exclusively for portfolio purposes. Some content has been modified to showcase technical writing best practices and might not represent the API's current or complete functionality. For comprehensive, accurate and up-to-date information, refer to the official project repository and documentation for the API.

***

# Table of Contents

1. [Overview](#overview)
2. [Base URL](#base-URL)
3. [Authentication](#authentication)
4. [Rate Limits](#rate-limits)
5. [Status and Error Codes](#status-and-error-codes)
6. [Pagination](#pagination)
7. [Getting Started](#getting-started)
8. [Tutorial: Get a 5-Day Forecast for a City](#tutorial-get-a-5-day-forecast-for-a-city)
9. [API Reference](#api-reference)

---

# Overview

The _OpenWeatherMap_ API is a weather data service that provides access to comprehensive data sourced from global and local models, satellites, radars, and weather stations. Developers can use the API to retrieve current weather conditions, hourly and daily forecasts, historical data, and bulk weather information for multiple locations worldwide.

## Common Use Cases

- Build real-time weather dashboards for websites or applications.
- Check weather forecasts for outdoor events and trigger contingency plans for extreme conditions.
- Monitor temperature, precipitation, and humidity for agriculture and crop management.
- Optimize delivery routes considering weather hazards for transportation.
- Adjust energy consumption based on temperature trends.
- Send emergency alerts for severe weather conditions, such as storms, hurricanes, and floods.

## Technical Details

- Organized around REST principles with resource-oriented URLs.
- Supports JSON by default, with optional XML and HTML formats.
- Uses form-encoded request bodies, standard HTTP response codes and API key-based authentication.

---

# Base URL

All API requests are made to the following base URL. When constructing requests, append the endpoint paths to this root URL. For security, the API is served over **HTTPS**, and all endpoints are versioned.

**Production:**

```

https://api.openweathermap.org

```

**Sandbox (for testing):** 

```

https://sandbox.api.openweathermap.org

```

---

# Authentication

The OpenWeatherMap API uses [API keys](#create-more-api-keys) to authenticate requests. All API requests _must_ be made over HTTPS. Calls made over plain HTTP and API requests without authentication _will fail_.

## Headers

Instead of using a dedicated header for authentication, enter your API key as a query parameter in requests.

For example:

```

GET https://api.openweathermap.org/data/2.5/weather?q=Boulder&appid=<YOUR_API_KEY>

```

Where **appid=<YOUR_API_KEY>** is your dedicated API key.

---

# Rate Limits

A rate limit is the number of requests the API can receive in a specific time period. Rate limiting ensures efficient API performance and prevents abuse. Once the limit is reached, API requests from the client will fail.

For authenticated users, the rate limit for the OpenWeatherMap API is 1,000 API requests per day at no cost. If you exceed this daily quota, you will be charged **$0.0015** per request.

## Subscription Plans

Each tier offers specific rate limits and monthly quotas for API calls:

|Plan           |Calls Per Minute|Monthly Call Limit|
|:--------------|:-----------------------|:-------------|
|Startup        |600 calls/minute        |10 million calls|
|Developer      |3,000 calls/minute      |100 million calls|
|Professional   |30,000 calls/minute     |1 billion calls  |
|Expert         |100,000 calls/minute    |3 billion calls  |
|Enterprise     |200,000 calls/minute    |5 billion calls  |


## Handling 429 Errors (Too Many Requests)

If your application exceeds per‑minute or daily quotas, the API responds with an HTTP 429 error response. Implement exponential backoff and honor the `Retry-After` header (when available). Consider caching frequently requested data and batching requests. In addition, select a subscription tier aligned with your expected load. If repeated 429s occur, reduce call frequency or upgrade your plan.

### Example: 429 Error Response

```
import time
import requests

API_KEY = "YOUR_API_KEY"
BASE_URL = "https://api.openweathermap.org/data/2.5/weather"
PARAMS = {"q": "London", "appid": API_KEY}

def call_owm_with_backoff(url, params, max_retries=5, base_delay=1.0):
    """Call OWM with exponential backoff on 429. Stops on non-retryable errors."""
    attempt = 0

    while True:
        resp = requests.get(url, params=params, timeout=10)
        if resp.status_code == 200:
            return resp.json()

        if resp.status_code == 429:
            # Try to honor Retry-After if server provides it
            retry_after = resp.headers.get("Retry-After")
            if retry_after is not None:
                delay = float(retry_after)
            else:
                # Exponential backoff with jitter
                delay = base_delay * (2 ** attempt) + (0.25 * time.time() % 0.25)

            attempt += 1
            if attempt > max_retries:
                raise RuntimeError(
                    f"Rate limit exceeded: too many 429 responses (attempts={attempt})."
                )

            print(f"Received 429. Backing off for {delay:.2f}s (attempt {attempt}/{max_retries})...")
            time.sleep(delay)
            continue

        # For other HTTP errors, raise with details
        resp.raise_for_status()

# Usage
try:
    data = call_owm_with_backoff(BASE_URL, PARAMS)
    print("Weather:", data.get("weather"))
except Exception as e:

```
---

# Status and Error Codes
Errors and statuses are returned with appropriate HTTP status codes and a structured JSON body.

## Example: JSON Error Response

```json
{
  "error": {
    "code": "invalid_request",
    "message": "Field 'name' is required.",
    "details": [
      { "field": "name", "issue": "missing" }
    ],
    "request_id": "req_8fA7ka"
  }
}
```

## Common HTTP Status Codes

|Code           |Description|When It Occurs|
|:--------------|:----------|:-------------|
|200            |OK         |Successful requests|
|201            |Created    |Resource created (POST)  |
|204            |No Content |Successful DELETE  |
|400            |Bad Request|Validation errors, malformed JSON  |
|401            |Unauthorized|Missing/invalid token|
|403            |Forbidden   |Insufficient permissions|
|404            |Not Found   |Resource does not exist|
|409            |Conflict    |duplicate or version conflict|
|429            |Too Many Requests|Rate limited|
|500            |Server Error|Unexpected server-side error

---

# Pagination

The OpenWeatherMap API does _not_ support traditional pagination mechanisms, such as `limit`, `offset`, or `page` parameters. Instead, it provides a simple way to control the number of results returned using the `cnt` parameter on certain endpoints.

## How `cnt` Works

The `cnt` parameter specifies the maximum number of data points to return in the response. 

It is commonly used in the following forecast endpoints:

- **Hourly Forecast** (/forecast/hourly): `cnt` limits the number of hourly entries. (For example, **`cnt`=24** returns 24 hours of data.)
- **Daily Forecast** (/forecast/daily): `cnt` limits the number of daily entries. (For example, **`cnt`=5** returns 5 days of data.)

For example, the following API request returns 24 hourly forecast entries for London:

```
GET https://api.openweathermap.org/data/2.5/forecast/hourly?q=London&cnt=24&appid=YOUR_API_KEY

```
> **Note:** `cnt` does _not_ implement true pagination. For example, you cannot request "page 2" or use offsets. If you need more data than `cnt` allows, you must construct additional requests with different query parameters (for example, for different time ranges or locations). There is no `limit` parameter in this API.
---

# Getting Started

Create an account, which generates your API key. You can create additional API keys on your account page, and edit, delete, or deactivate your keys. To test that you're all set up with OpenWeatherMap, use your API key and test it with curl using the Current Weather Data endpoint.

**Topics**:

- [Create an Account](#create-an-account)
- [Create More API Keys](#create-more-api-keys)
- [Get Started Using the OpenWeatherMap API](#get-started-using-the-OpenWeather-API)

## Create an Account

To get started using the OpenWeatherMap API, create an account. Once your account is created, the system generates your default API key.

**Procedure**:

1. Go to the OpenWeatherMap [Create New Account](https://home.openweathermap.org/users/sign_up) page.

2. On the **Create New Account** page, enter your username, email address, and password.

3. Select **Create Account**.

4. On the next page, complete the **Company** and **Purpose** fields and select **Save**.

5. From your email account, select to verify your email address.

   After your email address has been successfully confirmed, you will receive another email with your API key and a link to your account.

6. Access your [account page](https://home.openweathermap.org/api_keys).

---

![OpenWeatherMap Account Page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/OpenWeather_1.png "OpenWeatherMap Account Page")

---

> **Note:** Always make sure to use your API key in every API call.


## Create More API Keys

When you created your account, the OpenWeatherMap API generated a default API key for you. If needed, you can create additional API keys.

**Procedure**:

1. Access your [account page](https://home.openweathermap.org/api_keys).

2. In the **Create key** field, enter an API key name for the new API key you want to create.

3. Select **Generate**.

   The system adds the new API key to your account. You can edit, delete, or deactivate any API key on this page.

---

![Add API Key](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/OpenWeather_2a.png "Add API Key")

---

## Get Started Using the OpenWeatherMap API

To get started using the OpenWeatherMap API, you can use your API key and test it with curl (Client URL). 

> Curl is a command-line tool used to transfer data to or from a server using various protocols - most commonly **HTTP** and **HTTPS**.

**Before you begin**

Verify that curl is installed on your computer:

- For _macOS/Linux_, it is usually pre-installed. 
- For _Windows_, [download and install curl](https://curl.se/windows/) or use Git Bash.


**Procedure**:

1. From your [account page](https://home.openweathermap.org/api_keys), copy your API key.

2. From a CLI, test it with curl using the Current Weather Data endpoint:

```

curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=<YOUR_API_KEY>&units=metric"

```
Where the query parameters are:

- `q=London`: City in which you want to get data on the current weather.
- `appid=<YOUR_API_KEY>`: Your authentication key
- `units=metric`: Optional (for Celsius)

3. View the response, which should contain data about the current weather in London:

```json

{
  "coord": { "lon": -0.1257, "lat": 51.5085 },
  "weather": [ { "description": "light rain" } ],
  "main": { "temp": 12.34, "humidity": 81 },
  "name": "London"
}

```
Where the response elements are:

- `"coord": { "lon": -0.1257, "lat": 51.5085 }`: Latitude 51.5085 N and longitude -0.1257 W coordinates point to London, England.
- `"weather": [ { "description": "light rain" } ]`: Current weather conditions, which are "light rain." Typical for London!
- `main": { "temp": 12.34, "humidity": 81 }`: Temperature (in Celsius) and the relative humidity of the air is 81%.

If you get a similar response, you're all set up with the OpenWeatherMap API.

---

# Tutorial: Get a 5-Day Forecast for a City

## Introduction

This tutorial describes how to retrieve a 5-day forecast for a specific city. It involves sending a GET request and verifying that the OpenWeatherMap API returns a valid response.

## Prerequisites

Verify that you've completed all of the [Getting Started](#getting-started) tasks, including creating an account and getting an API key.

## Step 1: Get Geographic Coordinates of a Location

To retrieve any type of weather data, the OpenWeatherMap API requires that you specify the location by geographic coordinates (latitude and longitude) and not by location name. 

Since most people do not know the geographic coordinates of locations by memory, there is an API call that allows you to retrieve this data for any location. To limit the number of locations with the same name returned in the API response, use the `limit` parameter.

For this purpose, use the following API request syntax:

```

http://api.openweathermap.org/geo/1.0/direct?q={city name},{state code},{country code}&limit={limit}&appid={API key}

```

**Query Parameters**

|Parameter      |Description                                                                              |Type  |Required|Notes                     |
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------------------------| 
|`q`          |City name, state code (only for the US), and country code, divided by a comma. |string|required|
|`limit`      |Maximum number of locations with the same name returned in the API response.|number|required|                                                                                 
|`appid`      |Your unique API key, which you can access on your account page.                          |string|optional|


**Sample Request**

For example, to retrieve the geographic coordinates for the city of London in England, construct the following API request:

```

http://api.openweathermap.org/geo/1.0/direct?q=London&limit=5&appid={API key}

```

The API response will be similar to the following:

```
                
[
   {
      "name":"London",
      "local_names":{
         "ms":"London",
         "gu":"લંડન"
      },
      {
      "lat":51.5156177,
      "lon":-0.0919983,
      "country":"GB",
      "state":"England"
   },
   {
      "name":"London",
      "lat":37.1289771,
      "lon":-84.0832646,
      "country":"US",
      "state":"Kentucky"
   }
]

```
Based on this response, the geographic coordinates for London, England are: `lat`:**51.5156177** and `lon`:**-0.0919983**.

## Step 2: Retrieve a 5-Day Forecast for London, England

Now that you know the geographic coordinates you need, construct another API request that specifies retrieving the 5-day forecast for this location.

For example:

```
api.openweathermap.org/data/2.5/forecast?lat=51.5156177&lon=-0.0919983&cnt=5&appid={API key}

```

Where:

- `lat`: Latitude for London (51.5156177).
- `lon`: Longitude for London (-0.0919983).
- `cnt`: Number of timestamps returned in the API response. (Since we want to retrieve a 5-day forecast, we are specifying to receive 5 timestamps or 5 days of weather data.)
- `appid`: Your unique API key.


## Step 3: Verify that the Response is Successful

A successful response returns a 200 HTTP status code and JSON objects containing the 5-day forecast data:

```
      
{
   
   "cnt": 05,
  "list": [
    {
      "dt": 1661871600,
      "main": {
        "temp": 296.76,
        "feels_like": 296.98,
        "temp_min": 296.76,
        "temp_max": 297.87,
        "pressure": 1015,
        "sea_level": 1015,
        "grnd_level": 933,
        "humidity": 69,
        "temp_kf": -1.11
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "clouds": {
        "all": 100
      },
      "wind": {
        "speed": 0.62,
        "deg": 349,
        "gust": 1.18
      },
      "visibility": 10000,
      "pop": 0.32,
      "rain": {
        "3h": 0.26
      },
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2022-08-30 15:00:00"
    },
    {
      "dt": 1661882400,
      "main": {
        "temp": 295.45,
        "feels_like": 295.59,
        "temp_min": 292.84,
        "temp_max": 295.45,
        "pressure": 1015,
        "sea_level": 1015,
        "grnd_level": 931,
        "humidity": 71,
        "temp_kf": 2.61
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10n"
        }
      ],
      "clouds": {
        "all": 96
      },
      "wind": {
        "speed": 1.97,
        "deg": 157,
        "gust": 3.39
      },
      "visibility": 10000,
      "pop": 0.33,
      "rain": {
        "3h": 0.57
      },
      "sys": {
        "pod": "n"
      },
      "dt_txt": "2022-08-30 18:00:00"
    },
    {
      "dt": 1661893200,
      "main": {
        "temp": 292.46,
        "feels_like": 292.54,
        "temp_min": 290.31,
        "temp_max": 292.46,
        "pressure": 1015,
        "sea_level": 1015,
        "grnd_level": 931,
        "humidity": 80,
        "temp_kf": 2.15
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10n"
        }
      ],
      "clouds": {
        "all": 68
      },
      "wind": {
        "speed": 2.66,
        "deg": 210,
        "gust": 3.58
      },
      "visibility": 10000,
      "pop": 0.7,
      "rain": {
        "3h": 0.49
      },
      "sys": {
        "pod": "n"
      },
      "dt_txt": "2022-08-30 21:00:00"
    },
    ....
    {
      "dt": 1662292800,
      "main": {
        "temp": 294.93,
        "feels_like": 294.83,
        "temp_min": 294.93,
        "temp_max": 294.93,
        "pressure": 1018,
        "sea_level": 1018,
        "grnd_level": 935,
        "humidity": 64,
        "temp_kf": 0
      },
      "weather": [
        {
          "id": 804,
          "main": "Clouds",
          "description": "overcast clouds",
          "icon": "04d"
        }
      ],
      "clouds": {
        "all": 88
      },
      "wind": {
        "speed": 1.14,
        "deg": 17,
        "gust": 1.57
      },
      "visibility": 10000,
      "pop": 0,
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2022-09-04 12:00:00"
    }
  ]
  }
}
        
```
> **Note:** For more information about each endpoint in the API response, see [API Reference](#api-reference).

# API Reference

The API Reference provides detailed information about each API request, grouped by collection. 

Each API request includes the following data:

- Description or purpose of the API request
- HTTP method (GET for all OpenWeatherMap API requests)
- URL
- Request syntax
- Query parameters
- Sample request
- Sample response
- Response elements

## HTTP Methods in OpenWeatherMap 

All OpenWeatherMap API endpoints are designed for data retrieval _only_, so they use **HTTP GET** requests by default. There are no POST, PUT, or DELETE methods because the API does _not_ allow creating, updating, or deleting resources—only retrieving weather data.

When using curl, you don’t need to specify **-X GET** because it’s the default method. 

For example:

```
curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=<YOUR_API_KEY>&units=metric"

```
If you want to be explicit, you can include **-X GET** but it's _not_ mandatory:

```

curl -X GET "https://api.openweathermap.org/data/2.5/weather?q=London&appid=<YOUR_API_KEY>&units=metric"

```

## API Collections

- [Current and Forecast Weather Data](#current-and-forecast-weather-data)
- [Historical Weather Data](#historical-weather-data)
- [Bulk Download of Weather Data](#bulk-download-of-weather-data)

### Current and Forecast Weather Data

API requests related to retrieving current and forecast weather data. You can retrieve hourly and daily forecast data.

**API Requests:**

- [Get Current Weather Data](#get-current-weather-data)
- [Get Hourly Forecast Data](#get-hourly-forecast-data)
- [Get Daily Forecast Data](#get-daily-forecast-data)

### Get Current Weather Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve current weather data for any location on the globe. The data is collected and processed from different sources, such as global and local weather models, satellites, radars, and a vast network of weather stations. Data is available in JSON, XML, or HTML formats.

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://api.openweathermap.org/data/2.5/weather

### Request Syntax

```

https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API key}&mode={mode}&units={units}&lang={lang}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes                     |
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------------------------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve current weather data. |number|required|
|`lon`          |Longitude coordinate of the location for which you want to retrieve current weather data.|number|required|                                                                                 
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|
|`mode`         |Format of the response.                                                                  |string|optional|Valid values: **xml** or **html**.   If you do not use the `mode` parameter, the response is in JSON format by default.
|`units`        |Units of measurement displayed in the response.                                          |string|optional|Valid values: **standard**, **metric**, and **imperial**. If you do _not_ use the `units` parameter, **standard** units are applied by default.
|`lang`         |Language in which the response is displayed.                                             |string|optional|Default is **en**.


### Sample Request

```
https://api.openweathermap.org/data/2.5/weather?lat=44.34&lon=10.99&appid={API key}

```

### Sample Response (JSON)

```

{
   "coord": {
      "lon": 7.367,
      "lat": 45.133
   },
   "weather": [
      {
         "id": 501,
         "main": "Rain",
         "description": "moderate rain"
      }
   ],
   "main": {
      "temp": 284.2,
      "feels_like": 282.93,
      "temp_min": 283.06,
      "temp_max": 286.82,
      "pressure": 1021,
      "humidity": 60,
      "sea_level": 1021,
      "grnd_level": 910
   },
   "visibility": 10000,
   "wind": {
      "speed": 4.09,
      "deg": 121,
      "gust": 3.47
   },
   "rain": {
      "1h": 2.73
   },
   "clouds": {
      "all": 83
   }
}      

```              

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`coord`        |Top-level `coordinates` key.                                                                |string  |      |
|`coord.lon`    |Longitude of the location of the current weather data.                                      |number  |      |
|`coord.lat`    |Latitude of the location of the current weather data.                                       |number  |      |
|`weather`      |Top-level `weather` key.                                                                    |string  |      |
|`weather.id`   |ID of the weather condition group.                                                        |integer |For a list of IDs of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the first column in the tables.                
|`weather.main` |Group of weather conditions.                                                              |string  |For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the second column in the tables.
|`weather.description`|Description of the weather condition group.                                         |string|For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the third column in the tables.
|`main`| Top-level `temperature` key.                                                            |string|         |
|`main.temp`| Current exact temperature of the location.                                                   |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit** |
|`main.feels_like`| Current temperature of the location. This temperature parameter accounts for the human perception of weather.                       |number| Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit** |
|`main.temp_min`| Current minimum temperature of the location.                                             |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).           |
|`main.temp.max`| Current maximum temperature of the location.                                             |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).          |    
|`main.pressure`| Current atmospheric pressure at sea level.                                               |number|          |
|`main.humidity`| Current percentage of humidity in the air.                                               |number|          |
|`main.sea_level`| Current atmospheric pressure at sea level.                                                      |number|          |
|`main.grnd_level`| Current atmospheric pressure at ground level.                                                  |number|          |
|`visibility`| Current visibility factor, measured in kilometers (km).                                             |number|Maximum value: **10 km**
|`wind`| Top-level `wind` key.                                                                                |string|                  |
|`wind.speed`| Current wind speed.                                                                          |number| Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`wind.deg`| Current wind direction.                                                                        |number| Value is in meteorological degrees.
|`wind.gust`| Current wind gust.                                                                            |number|Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`rain`| Top-level `rain` key.                                                                                |string|
|`rain.1h`| Current amount of precipitation.                                                                |number| Unit of measurement is **mm/h**.|
|`clouds`| Top-level `clouds` key.                                                                            |string|
|`clouds.all`| Current percentage of cloudiness.                                                            |number|
                                            
### Get Hourly Forecast Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve hourly forecast data for any location on the globe. You can retrieve weather forecast data for up to 4 days in advance for every hour during the specified time period. Response data is available in JSON or XML formats.

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://api.openweathermap.org/data/2.5/forecast/hourly

### Request Syntax

```

https://api.openweathermap.org/data/2.5/forecast/hourly?lat={lat}&lon={lon}&appid={API key}&mode={mode}&cnt={limit_timestamps}&lang={lang}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes                     |
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------------------------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve hourly weather data. |number|required|
|`lon`          |Longitude coordinate of the location for which you want to retrieve hourly weather data.|number|required|                                                                                 
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|
|`mode`         |Format of the response.                                                                  |string|optional|Valid values: **xml** or **json**.   If you do not use the `mode` parameter, the response is in JSON format by default.
|`cnt`          |Limits the number of timestamps (hourly forecasts) returned in the response.           |integer|optional|For more information, see [Limitation of results](https://openweathermap.org/api/hourly-forecast#limit).                           |
|`lang`         |Language in which the response is displayed.                                             |string|optional|Default is **en**.          |


### Sample Request

```
https://pro.openweathermap.org/data/2.5/forecast/hourly?lat=44.34&lon=10.99&appid={API key}

```

### Sample Response (JSON)

```
                    
{
  "cnt": 96,
  "list": [
    {
      "dt": 1661875200,
      "main": {
        "temp": 296.34,
        "feels_like": 296.02,
        "temp_min": 296.34,
        "temp_max": 298.24,
        "pressure": 1015,
        "humidity": 50,
        "sea_level": 1015,
        "grnd_level": 933      
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "clouds": {
        "all": 97
      },
      "wind": {
        "speed": 1.06,
        "deg": 66,
        "gust": 2.16
      },
      "visibility": 10000,
      "pop": 0.32,
      "rain": {
        "1h": 0.13
      },
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2022-08-30 16:00:00"
    },
    {
      "dt": 1661878800,
      "main": {
        "temp": 296.31,
        "feels_like": 296.07,
        "temp_min": 296.2,
        "temp_max": 296.31,
        "pressure": 1015,
        "humidity": 53,
        "sea_level": 1015,
        "grnd_level": 932   
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "clouds": {
        "all": 95
      },
      "wind": {
        "speed": 1.58,
        "deg": 103,
        "gust": 3.52
      },
      "visibility": 10000,
      "pop": 0.4,
      "rain": {
        "1h": 0.24
      },
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2022-08-30 17:00:00"
    },
    {
      "dt": 1661882400,
      "main": {
        "temp": 294.94,
        "feels_like": 294.74,
        "temp_min": 292.84,
        "temp_max": 294.94,
        "pressure": 1015,
         "humidity": 60,
        "sea_level": 1015,
        "grnd_level": 931   
      },
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10n"
        }
      ],
      "clouds": {
        "all": 93
      },
      "wind": {
        "speed": 1.97,
        "deg": 157,
        "gust": 3.39
      },
      "visibility": 10000,
      "pop": 0.33,
      "rain": {
        "1h": 0.2
      },
      "sys": {
        "pod": "n"
      },
      "dt_txt": "2022-08-30 18:00:00"
    },
    {
      "dt": 1662217200,
      "main": {
        "temp": 294.14,
        "feels_like": 293.99,
        "temp_min": 294.14,
        "temp_max": 294.14,
        "pressure": 1014,
        "humidity": 65,
        "sea_level": 1014,
        "grnd_level": 931
      },
      "weather": [
        {
          "id": 804,
          "main": "Clouds",
          "description": "overcast clouds",
          "icon": "04d"
        }
      ],
      "clouds": {
        "all": 100
      },
      "wind": {
        "speed": 0.91,
        "deg": 104,
        "gust": 1.92
      },
      "visibility": 10000,
      "pop": 0.53,
      "sys": {
        "pod": "d"
      },
      "dt_txt": "2022-09-03 15:00:00"
    }
  ]

  }
}
                                      
```              

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`cnt`          |Number of timestamps returned in the API response.                                        |integer |      |
|`list`         |Top-level `list` key.                                                                     |string| |
|`list.dt`      |Timestamp (date and time) of the forecasted data.                                         |string| |Values are in UTC time zone.|
|`list.main`| Top-level of the list for the specified hourly forecast.                                     |string|         |
|`list.main.temp`| Forecasted temperature of the location for the specified hour.                          |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**.         |
|`list.main.feels_like`| Forecasted temperature of the location for the specified hour. This temperature parameter accounts for the human perception of weather. |number| Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**.           |
|`list main.temp_min`| Forecasted minimum temperature of the location for the specified hour.              |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).           |
|`list.main.temp.max`| Forecasted maximum temperature of the location for the specified hour.              |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).          |    
|`list.main.pressure`| Forecasted atmospheric pressure at sea level of the location for the specified hour.    |number|          |
|`list.main.humidity`| Forecasted percentage of humidity in the air of the location for the specified hour.    |number|          |
|`list.main.sea_level`| Forecasted atmospheric pressure at sea level of the location for the specified hour.   |number|          |
|`list.main.grnd_level`| Forecasted atmospheric pressure at ground level of the location for the specified hour.|number|          |
|`list.weather`      |Top-level `weather` key of the list for the specified hourly forecast.               |string  |      |
|`list.weather.id`   |ID of the weather condition group for the specified hourly forecast.                 |integer |For a list of IDs of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the first column in the tables.                
|`list.weather.main` |Group of weather conditions for the specified hourly forecast.                       |string  |For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the second column in the tables.
|`list.weather.description`|Description of the weather condition group for the specified hourly forecast.  |string|For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the third column in the tables.
|`list.weather.icon`| ID of the weather icon for the specified hourly forecast.                            |string|                   |
|`list.clouds`| Top-level `clouds` key for the specified hourly forecast.                                  |string|                   |
|`list.clouds.all`| Current percentage of cloudiness for the specified hourly forecast.                    |number|                   |
|`list.wind`| Top-level `wind` key for the specified hourly forecast.                                      |string|                  |
|`list.wind.speed`| Forecasted wind speed of the location for the specified hour.                          |number| Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`list.wind.deg`| Forecasted wind direction of the location for the specified hour.                        |number| Value is in meteorological degrees.
|`list.wind.gust`| Forecasted wind gust of the location for the specified hour.                            |number|Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`list.rain`| Top-level `rain` key for the specified hourly forecast.                                      |string|
|`list.rain.1h`| Forecasted volume of precipitation of the location for the specified hour.                |number| Unit of measurement is **mm/h**.|
|`list.snow`| Top-level `snow` key for the specified hourly forecast.                                      |string|                     |
|`list.snow.1h`| Forecasted volume of snow of the location for the specified hour.                         |number| Unit of measurement is **mm/h**.|
|`list.visibility`| Forecasted visibility factor of the location for the specified hour, measured in kilometers (km). |number|Maximum value: **10 km**.
|`list.pop`| Probability of precipitation of the location for the specified hour.                            |number| Valid values are between **0** and **1**, where **0**=0%, and **1**=100%. For example, a value of **0.5** would be a 50% chance of precipitation for the specified hour.
|`list.sys`| Top-level `sys` key for the specified hourly forecast.                                        |string|                    |
|`list.sys.pod`| Part of the day for the specified hourly forecast.                                        |string| Valid values: **n** and **d**, where **n**=night and **d**=day.|
|`list.dt_txt`| Time that the data was forecasted.                                                         |string|Values are in UTC time zone.|


### Get Daily Forecast Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve daily forecast data for any location on the globe. You can retrieve weather forecast data for up to 16 days in advance. Response data is available in JSON or XML formats.

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://api.openweathermap.org/data/2.5/forecast/daily

### Request Syntax

```

https://api.openweathermap.org/data/2.5/forecast/daily?lat={lat}&lon={lon}&appid={API key}&mode={mode}&cnt={limit_days}&units={unit}&lang={lang}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes                     |
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------------------------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve daily weather data. |number|required|
|`lon`          |Longitude coordinate of the location for which you want to retrieve daily weather data.|number|required|                                                                                 
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|
|`mode`         |Format of the response.                                                                  |string|optional|Valid values: `xml` or `json`.   If you do not use the `mode` parameter, the response is in JSON format by default.
|`cnt`          |Limits the number of days returned in the response.                               |integer|optional|For more information, see [Limitation of results](https://openweathermap.org/api/hourly-forecast#limit).                           |
|`units`        |Unit of measurement applied to values returned in the response.                   |string| optional|Valid values: `standard`, `metric`, and `imperial`. If you do not use the '`units` parameter, the `standard` unit of measurement is applied by default.
|`lang`         |Language in which the response is displayed.                                             |string|optional|Default is `en`.          |


### Sample Request

```
https://pro.openweathermap.org/data/2.5/forecast/daily?lat=44.34&lon=10.99&appid={API key}&units=metric&lang=en&cnt=10

```

### Sample Response (JSON)

```
                 
{
  "city": {
      "coord": {
      "lon": 10.99,
      "lat": 44.34
    },
    "timezone": 7200
  },
  "cnt": 10,
  "list": [
    {
      "dt": 1661857200,
      "temp": {
        "day": 299.66,
        "min": 288.93,
        "max": 299.66,
        "night": 290.31,
        "eve": 297.16,
        "morn": 288.93
      },
      "feels_like": {
        "day": 299.66,
        "night": 290.3,
        "eve": 297.1,
        "morn": 288.73
      },
      "pressure": 1017,
      "humidity": 44,
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "speed": 2.7,
      "deg": 209,
      "gust": 3.58,
      "clouds": 53,
      "pop": 0.7,
      "rain": 2.51
    },
    {
      "dt": 1661943600,
      "temp": {
        "day": 295.76,
        "min": 287.73,
        "max": 295.76,
        "night": 289.37,
        "eve": 292.76,
        "morn": 287.73
      },
      "feels_like": {
        "day": 295.64,
        "night": 289.45,
        "eve": 292.97,
        "morn": 287.59
      },
      "pressure": 1014,
      "humidity": 60,
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "speed": 2.29,
      "deg": 215,
      "gust": 3.27,
      "clouds": 66,
      "pop": 0.82,
      "rain": 5.32
    },
    {
      "dt": 1662030000,
      "temp": {
        "day": 293.38,
        "min": 287.06,
        "max": 293.38,
        "night": 287.06,
        "eve": 289.01,
        "morn": 287.84
      },
      "feels_like": {
        "day": 293.31,
        "night": 287.01,
        "eve": 289.05,
        "morn": 287.85
      },
      "pressure": 1014,
      "humidity": 71,
      "weather": [
        {
          "id": 500,
          "main": "Rain",
          "description": "light rain",
          "icon": "10d"
        }
      ],
      "speed": 2.67,
      "deg": 60,
      "gust": 2.66,
      "clouds": 97,
      "pop": 0.84,
      "rain": 4.49
    },
  }        
                                                                        
```              

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`city`         |Top-level 'city` key for the location of the forecast.                                    |string|        |
|`city.coord`   |Top-level `coord` key for the coordinates of the location of the forecast.                |string|        |
|`city.coord.lat`|Latitude of the location of the forecast.                                                |number|        |
|`city.coord.lon`|Longitude of the location of the forecast.                                               |number|        |
|`timezone`| Time zone of the location of the forecast.                                                    |string| Time zone is displayed in relation to UTC time zone (shift in seconds).
|`cnt`          |Number of days returned in the API response.                                              |integer |      |
|`list`         |Top-level `list` key.                                                                     |string| |
|`list.dt`      |Timestamp (date and time) of the forecasted data.                                         |string| |Values are in UTC time zone.|
|`list.temp`| Top-level `temp` key for the specified daily forecast.                                     |string|         |
|`list.temp.day`| Forecasted temperature at 12:00 local time for the specified date.                                  |number| Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min). |
|`list.temp_min`| Forecasted minimum temperature of the location for the specified day.              |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).           |
|`list.temp.max`| Forecasted maximum temperature of the location for the specified day.              |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min). 
|`list.temp.night`| Forecasted temperature at 00:00 local time for the specified date.          |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).         |
|`list.temp.eve`| Forecasted temperature at 18:00 local time for the specified date.          |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).         |
|`list.temp.morn`| Forecasted temperature at 06:00 local time for the specified date.          |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).         |
|`list.feels_like`| Top-level `list.feels_like` key.                                                           |string| 
|`list.feels_like.day`| Forecasted temperature at 12:00 local time for the specified date. This temperature parameter accounts for the human perception of weather.|number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).|
|`list.feels_like.night`| Forecasted temperature at 00:00 local time for the specified date. This temperature parameter accounts for the human perception of weather.|number| Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).|
|`list.feels_like.eve`| Forecasted temperature at 18:00 local time for the specified date. This temperature parameter accounts for the human perception of weather.|number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).|
|`list.feels_like.morn`| Forecasted temperature at 06:00 local time for the specified date. This temperature parameter accounts for the human perception of weather.|number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).|
|`list.pressure`| Forecasted atmospheric pressure at sea level of the location for the specified day.    |number|          |
|`list.humidity`| Forecasted percentage of humidity in the air of the location for the specified day.    |number|          |
|`list.weather`      |Top-level `weather` key of the list for the specified daily forecast.               |string  |      |
|`list.weather.id`   |ID of the weather condition group for the specified daily forecast.                 |integer |For a list of IDs of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the first column in the tables.                
|`list.weather.main` |Group of weather conditions for the specified daily forecast.                       |string  |For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the second column in the tables.
|`list.weather.description`|Description of the weather condition group for the specified daily forecast.  |string|For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the third column in the tables.
|`list.weather.icon`| ID of the weather icon for the specified daily forecast.                            |string|                   |
|`list.speed`| Forecasted maximum wind speed of the location for the specified day.                          |number| Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`list.deg`| Forecasted wind direction of the location for the specified day.                        |number| Value is in meteorological degrees.
|`list.gust`| Forecasted wind gust of the location for the specified day.                            |number|Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`list.clouds`| Percentage of cloudiness for the specified day.                                      |number|                   |
|`list.rain`|Forecasted volume of precipitation of the location for the specified day.                |number| Unit of measurement is **mm/h**.|
|`list.snow`| Forecasted volume of snow of the location for the specified day.                         |number| Unit of measurement is **mm/h**.|
|`list.pop`| Probability of precipitation of the location for the specified day.                       |number| Valid values are between **0** and **1**, where **0**=0%, and **1**=100%. For example, a value of **0.5** would be a 50% chance of precipitation for the specified day.

### Historical Weather Data

API requests related to retrieving historical weather data. You can retrieve hourly historical weather data for any location on the globe, and download this data in JSON or CSV formats. In addition, you can retrieve aggregated statistical data for the current year. Lastly, you can retrieve accumulated temperature and precipitation data for a specific past date range.

**API Requests:**

- [Get Hourly Historical Weather Data](#get-hourly-historical-weather-data)
- [Get Aggregated Annual Statistical Weather Data](#get-aggregated-annual-statistical-weather-data)
- [Get Accumulated Temperature Data](#get-accumulated-temperature-data)
- [Get Accumulated Precipitation Data](#get-accumulated-precipitation-data)

### Get Hourly Historical Weather Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve hourly historical weather data for any location on the globe. You can also download this data in JSON or CSV formats - see the [History Bulk](https://openweathermap.org/history-bulk) and the [History Forecast Bulk](https://openweathermap.org/api/history-forecast-bulk) APIs. 

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://history.openweathermap.org/data/2.5/history/city

### Request Syntax

```

https://history.openweathermap.org/data/2.5/history/city?lat={lat}&lon={lon}&appid={API key}&type=hour&start={start_date}&end={end_date}&cnt={timestamps_limit}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes                     |
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------------------------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve hourly historical weather data. |number|required|
|`lon`          |Longitude coordinate of the location for which you want to retrieve hourly historical data.|number|required| 
|`type`         |Type of historical data you want to retrieve.                                            |string| required| The value for this parameter should be: `hour`.|                                                                                
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|
|`start`         |Start date of the date range for which you want to retrieve data.                       |string|optional|Dates are in unix time, UTC time zone. For example: 1369728000.
|`end`        |End date of the date range for which you want to retrieve data.                       |string|optional|Dates are in unix time, UTC time zone. For example: 1369728000.
|`cnt`         |Number of timestamps returned in the API response.                                    |string|optional|Displays one item of data per hour. Can be used instead of the parameter, `end`.


### Sample Request

```
https://history.openweathermap.org/data/2.5/history/city?lat=41.85&lon=-87.65&appid={API key}

```

### Sample Response (JSON)

```                   
{
   "cnt": 24,
   "list": [
   {
   "dt": 1578384000,
   "main": {
     "temp": 275.45,
     "feels_like": 271.7,
     "pressure": 1014,
     "humidity": 74,
     "temp_min": 274.26,
     "temp_max": 276.48
   },
   "wind": {
     "speed": 2.16,
     "deg": 87
   },
   "clouds": {
     "all": 90
   },
   "weather": [
     {
       "id": 501,
       "main": "Rain",
       "description": "moderate rain",
       "icon": "10n"
     }
   ],
   "rain": {
     "1h": 0.9
   }
 },
}      

```              

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`cnt`        |Number of timestamps returned in the API response.                                          |integer| For example, if `cnt`= 24, 24 timestamps, or historical hourly data for 24 hours (1 day), are returned in the response.     |
|`list`    |Top-level `list` key.                                                                           |string|      |
|`dt`    |Timestamp (date and time) of the historical data.                                                 |string| |Values are in UTC time zone.|
|`main`| Top-level `temperature` key.                                                                       |string|         |
|`main.temp`| Temperature of the location for the specified timestamp.                                      |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit** |
|`main.feels_like`| Temperature of the location for the specified timestamp. This temperature parameter accounts for the human perception of weather.                       |number| Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit** |
|`main.pressure`| Atmospheric pressure at sea level for the specified timestamp.                           |number|          |
|`main.humidity`| Percentage of humidity in the air for the specified timestamp.                           |number|          |
|`main.temp_min`| Minimum temperature of the location for the specified timestamp.                         |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).           |
|`main.temp.max`| Maximum temperature of the location for the specified timestamp.                         |number|Unit default value: **Kelvin**, Metric: **Celsius**, Imperial: **Fahrenheit**. For more information, see [Min/max temperature in Current Weather API](https://openweathermap.org/current#min).          |    
|`main.sea_level`| Atmospheric pressure at sea level for the specified timestamp.                          |number|          |
|`main.grnd_level`| Atmospheric pressure at ground level for the specified timestamp.                      |number|          |
|`wind`| Top-level `wind` key.                                                                             |string|                  |
|`wind.speed`| Wind speed for the specified timestamp.                                                     |number| Unit default: **meters per second**, Metric: **meters per second**, Imperial: **miles per hour**.|
|`wind.deg`| Wind direction for the specified timestamp.                                                   |number| Value is in meteorological degrees.|
|`clouds`| Top-level `clouds` key.                                                                         |string|
|`clouds.all`| Percentage of cloudiness for the specified timestamp.                                       |number|
|`rain`| Top-level `rain` key.                                                                                |string|
|`rain.1h`| Volume of precipitation for the last hour for the specified timestamp.                         |number| Unit of measurement is **mm/h**.|
|`rain.3h`| Volume of precipitation for the last 3 hours for the specified timestamp.                      |number| Unit of measurement is **mm/h**.|
|`snow`| Top-level `snow` key.                                                                             |string|
|`snow.1h`| Volume of snow for the last hour for the specified timestamp.                         |number| Unit of measurement is **mm/h**.|
|`snow.3h`| Volume of snow for the last 3 hours for the specified timestamp.                      |number| Unit of measurement is **mm/h**.|
|`weather`      |Top-level `weather` key.                                                                 |string  |      |
|`weather.id`   |ID of the weather condition group.                                                        |integer |For a list of IDs of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the first column in the tables.                
|`weather.main` |Group of weather conditions.                                                              |string  |For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the second column in the tables.
|`weather.description`|Description of the weather condition group.                                         |string|For a list of weather condition groups, on the [Weather Conditions](https://openweathermap.org/weather-conditions) page, under **Weather condition codes**, view the third column in the tables.
|`weather icon`|ID of the weather icon.|number|          |

### Get Aggregated Annual Statistical Weather Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve aggregated statistical data for a specific location in the current year. This is useful when analyzing climate indicators and formulating a statistical approach to weather forecasting. 

Using this endpoint, you can request basic statistical data for the following weather characteristics:

* Temperature
* Pressure
* Humidity
* Wind
* Precipitation
* Clouds

All statistical weather data can only be obtained in JSON format. The frequency of the data update is 1 hour.

> This API endpoint does _not_ return real historical data. It returns statistically calculated data based on real historical data for a specific period of time.

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://history.openweathermap.org/data/2.5/aggregated/year

### Request Syntax

```

https://history.openweathermap.org/data/2.5/aggregated/year?lat={lat}&lon={lon}&appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve annual statistical historical weather data. |number|required|
|`lon`          |Longitude coordinate of the location for which you want to retrieve annual statistical data.|number|required|                                                                             
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|

### Sample Request

```
https://history.openweathermap.org/data/2.5/aggregated/year?lat=35&lon=139&appid={API key}

```

### Sample Response (JSON)

```                   
                     
{
"result":[
   {
      "month": 1,
      "day": 1,
      "temp":{
         "record_min":274.44,
         "record_max":290.45,
         "average_min":276.79,
         "average_max":286.5,
         "median":281.26,
         "mean":281.29,
         "p25":278.57,
         "p75":283.83,
         "st_dev":3.69,
         "num":136
      },
      "pressure":{
         "min":1014,
         "max":1026,
         "median":1021,
         "mean":1020.5,
         "p25":1019,
         "p75":1023,
         "st_dev":3.25,
         "num":135
      },
      "humidity":{
         "min":23,
         "max":100,
         "median":70,
         "mean":65.88,
         "p25":47,
         "p75":82,
         "st_dev":20.63,
         "num":133
      },
      "wind":{
         "min":0,
         "max":10,
         "median":1,
         "mean":2.36,
         "p25":1,
         "p75":3,
         "st_dev":2.3,
         "num":136
      },
      "precipitation":{
         "min":0,
         "max":0.3,
         "median":0,
         "mean":0.01,
         "p25":0,
         "p75":0,
         "st_dev":0.04,
         "num":136
      },
      "clouds":{
         "min":0,
         "max":90,
         "median":1,
         "mean":20.18,
         "p25":1,
         "p75":40,
         "st_dev":31.91,
         "num":136
      }
   },
   .....
 ]
}
                                      
```              

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`result`       |Top-level `result` key.                                                                   |string|        |
|`result.month` |Month in the current year of the statistical data.                                        |integer|       |
|`result.day`   |Day of the month in the current year of the statistical data.                             |integer|       |
|`result.temp`  |Top-level `temp` key.                                                                     |string|        |
|`result.temp.record_min`|Absolute minimum temperature on this date based on all historical measurements.  |number| Value is in the **Kelvin** unit of measurement.|
|`result.temp.record_max`|Absolute maximum temperature on this date based on all historical measurements.  |number| Value is in the **Kelvin** unit of measurement.|
|`result.temp.average_min`|Average of all minimum temperature values for this date.                        |number| Value is in the **Kelvin** unit of measurement.|
|`result.temp.average_max`|Average of all maximum temperature values for this date.                        |number| Value is in the **Kelvin** unit of measurement.|
|`result.temp.median` | Median value of the temperature for this date.                                     |number| For more information, see [Median values](https://en.wikipedia.org/wiki/Median).|
|`result.temp.mean`|Average of all temperature measurements for this date.                                             |number| Value is in the **Kelvin** unit of measurement.|
|`result.temp.p25`| First quartile value of the temperature.                                                            |number| For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.temp.p75`| Third quartile value of the temperature.                                                            |number| For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.temp.st_dev`| Standard deviation of the temperature.                                                           |number| For more information, see [Standard deviation values](https://en.wikipedia.org/wiki/Standard_deviation).|
|`result.temp.num`| Number of measurements.                                                                             |number|                 |
|`result.pressure`  |Top-level `pressure` key.                                                                          |string|        |
|`result.pressure.min`|Absolute minimum pressure on this date based on all historical measurements.  |number| Value is in the **hPa (hectopascal)** unit of measurement.|
|`result.pressure.max`|Absolute maximum pressure on this date based on all historical measurements.  |number| Value is in the **hPa (hectopascal)** unit of measurement.|
|`result.pressure.median` | Median value of the pressure for this date.                              |number| Value is in the **hPa (hectopascal)** unit of measurement. For more information, see [Median values](https://en.wikipedia.org/wiki/Median).|
|`result.pressure.mean`|Average of all pressure measurements for this date.                                             |number| Value is in the **hPa (hectopascal)** unit of measurement.|
|`result.pressure.p25`|First quartile value of the pressure.                                                            |number| Value is in the **hPa (hectopascal)** unit of measurement. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.pressure.p75`|Third quartile value of the pressure.                                                            |number| Value is in the **hPa (hectopascal)** unit of measurement. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.pressure.st_dev`| Standard deviation of the pressure.                                                           |number| Value is in the **hPa (hectopascal)** unit of measurement.For more information, see [Standard deviation values](https://en.wikipedia.org/wiki/Standard_deviation).|
|`result.pressure.num`| Number of measurements.                                                                          |number|                    |
|`result.humidity`  |Top-level `humidity` key.                                                                          |string|        |
|`result.humidity.min`|Absolute minimum percentage of humidity on this date based on all historical measurements.  |number|                |
|`result.humidity.max`|Absolute maximum percentage of humidity on this date based on all historical measurements.  |number|                |
|`result.humidity.median` | Median value percentage of humidity for this date.                                     |number| For more information, see [Median values](https://en.wikipedia.org/wiki/Median).|
|`result.humidity.mean`|Average percentage of all humidity measurements for this date.                              |number|             |
|`result.humidity.p25`| First quartile value of the humidity percentage.                                            |number| For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.humidity.p75`| Third quartile value of the humidity percentage.                                             |number| For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.humidity.st_dev`| Standard deviation of the humidity percentage.                                            |number| For more information, see [Standard deviation values](https://en.wikipedia.org/wiki/Standard_deviation).|
|`result.humidity.num`| Number of measurements.                                                                          |number|                    |
|`result.wind`  |Top-level `wind` key.                                                                          |string|        |
|`result.wind.min`|Absolute minimum wind speed on this date based on all historical measurements.  |number| The unit of measurement is **meters per seconds**.|
|`result.wind.max`|Absolute maximum wind speed on this date based on all historical measurements.  |number| The unit of measurement is **meters per seconds**.|
|`result.wind.median` | Median value of the wind speed for this date.                                                 |number| The unit of measurement is **meters per seconds**. For more information, see [Median values](https://en.wikipedia.org/wiki/Median).|
|`result.wind.mean`|Average of all wind speed measurements for this date.                                             |number| The unit of measurement is **meters per seconds**.|
|`result.wind.p25`| First quartile value of the wind speed.                                                            |number| The unit of measurement is **meters per seconds**. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.wind.p75`| Third quartile value of the wind speed.                                                            |number| The unit of measurement is **meters per seconds**. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.wind.st_dev`| Standard deviation of the wind speed.                                                           |number| The unit of measurement is **meters per seconds**. For more information, see [Standard deviation values](https://en.wikipedia.org/wiki/Standard_deviation).|
|`result.wind.num`| Number of measurements. 
|`result.precipitation`  |Top-level `precipitation` key.                                                                          |string|        |
|`result.precipitation.min`|Absolute minimum precipitation on this date based on all historical measurements.  |number| The unit of measurement is **mm**.|
|`result.precipitation.max`|Absolute maximum precipitation on this date based on all historical measurements.  |number| The unit of measurement is **mm**.|
|`result.precipitation.median` | Median value of the wind speed for this date.                                 |number| The unit of measurement is **mm**. For more information, see [Median values](https://en.wikipedia.org/wiki/Median).|
|`result.precipitation.mean`|Average of all wind speed measurements for this date.                             |number| The unit of measurement is **mm**.|
|`result.precipitation.p25`| First quartile value of the wind speed.                                                            |number| The unit of measurement is **mm**. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.precipitation.p75`| Third quartile value of the wind speed.                                                            |number| The unit of measurement is **mm**. For more information, see [Quartile values](https://en.wikipedia.org/wiki/Quartile).|
|`result.precipitation.st_dev`| Standard deviation of the wind speed.                                                           |number| The unit of measurement is **mm**. For more information, see [Standard deviation values](https://en.wikipedia.org/wiki/Standard_deviation).|
|`result.precipitation.num`| Number of measurements.                                                                             |number|            |


### Get Accumulated Temperature Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve accumulated temperature data for a specific location within a specified date range. Accumulated _temperature_ is the sum, measured in degrees, by which the actual air temperature rises above or falls below a threshold level during the specified date range. 

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://history.openweathermap.org/data/2.5/history/accumulated_temperature

### Request Syntax

```

https://history.openweathermap.org/data/2.5/history/accumulated_temperature?lat={lat}&lon={lon}&start={start_date}&end={end_date}&threshold={threshold_temp}&appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve accumulated temperature data. |number|required|    |
|`lon`          |Longitude coordinate of the location for which you want to retrieve accumulated temperature data.|number|required|    |                                                                             
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|        |
|`start`        |Start date of the specified date range.                                                  |string|required|Date is in unix time in UTC time zone. For example: 1586445367.        |        |
|`end`          |End date of the specified date range.                                                    |string|required|Date is in unix time in UTC time zone. For example: 1589445367.        |
|`threshold`    |Minimum temperature by which to retrieve accumulated temperature data.            |number|optional| All values smaller than the set value for `threshold` are not included in the accumulated temperature data.       |

### Sample Request

```
http://history.openweathermap.org/data/2.5/history/accumulated_temperature?lat=51.51&lon=-0.13&start=1586853378&end=1589445367&threshold=284&appid={API key}

```

### Sample Response (JSON)

```                   
              
{
  "date": "2025-4-17",
  "temp": 574.37,
  "count": 2
},
                                                   
```     
> This sample response shows an example object within a larger JSON response. In the actual JSON response, multiple date objects within the specified date range are returned. For example, if the date range is 4/1/2025-4/15/2025, the JSON response includes 15 objects with accumulated temperature data for each date from 4/1/2025-4/15/2025.         

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`date`         |Date of the accumulated temperature data.                                                 |string  |      |
|`temp`         |Temperature based on accumulated indicators on the specified date.                        |number  |The unit of measurement is **Kelvin**.|
|`count`        |Number of data measurements used in the accumulation of this data.                        |integer|               |

### Get Accumulated Precipitation Data

### Description

Use geographical coordinates (latitude and longitude) to retrieve accumulated precipitation for a specific location within a specified date range. Accumulated _precipitation_ is the sum, measured in millimeters, of daily precipitation during the specified date range.

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://history.openweathermap.org/data/2.5/history/accumulated_precipitation

### Request Syntax

```

http://history.openweathermap.org/data/2.5/history/accumulated_precipitation?lat={lat}&lon={lon}&start={start}&end={end}&appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------| 
|`lat`          |Latitude coordinate of the location for which you want to retrieve accumulated precipitation data. |number|required|    |
|`lon`          |Longitude coordinate of the location for which you want to retrieve accumulated precipitation data.|number|required|    |                                                                             
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|        |
|`start`        |Start date of the specified date range.                                                  |string|required|Date is in unix time in UTC time zone. For example: 1586445367.        |        |
|`end`          |End date of the specified date range.                                                    |string|required|Date is in unix time in UTC time zone. For example: 1589445367.        |

### Sample Request

```
http://history.openweathermap.org/data/2.5/history/accumulated_precipitation?lat=51.51&lon=-0.12&start=1586853378&end=1589445367&appid={API key}

```

### Sample Response (JSON)

```                                       
{
  "date": "2025-4-25",
  "rain": 0.6,
  "count": 2
},  
                                                   
```    
> This sample response shows an example object within a larger JSON response. In the actual JSON response, multiple date objects within the specified date range are returned. For example, if the date range is 4/1/2025-4/15/2025, the JSON response includes 15 objects with accumulated precipitation data for each date from 4/1/2025-4/15/2025.          

### Response Elements

|Element        |Description                                                                               |Type    |Notes|
|:--------------|:---------------------------------------------------------------------------------------- |:-------|------| 
|`date`         |Date of the accumulated precipitation data.                                               |string  |      |
|`temp`         |Precipitation based on accumulated indicators on the specified date.                      |number  |The unit of measurement is **mm**.|
|`count`        |Number of data measurements used in the accumulation of this data.                        |integer|               |

> The `threshold` parameter is _not_ used. The whole amount of precipitation data is provided for a specific period.

### Bulk Download of Weather Data

API requests related to retrieving and downloading updated current, forecasted, and 7-day historical weather data for numerous cities and zip code areas in Europe, England, and the United States in JSON or CSV file formats.

**API Requests:**

- [Get Current Weather Data in Bulk](#get-current-weather-data-in-bulk)
- [Get Forecasted Weather Data in Bulk](#get-forecasted-weather-data-in-bulk)
- [Get 7-day Archived Weather Data in Bulk](#get-7-day-archived-weather-data-in-bulk)

### Get Current Weather Data in Bulk

### Description

You can retrieve and download updated current weather data for numerous cities and zip code areas in Europe, England, and the United States in JSON or CSV file formats. 

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}

### Request Syntax

```

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}?appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------| 
|`{BULK_FILE-NAME}`|Filename of the file that contains current weather data for the bulk list of locations you want. |number|required|For the list of files, see [Current weather bulks](https://openweathermap.org/bulk#bulk_current).   |                                                                         
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|        |

### Sample Request

```

https://bulk.openweathermap.org/snapshot/weather_14.json.gz?appid={API key}

```

### Download the Bulk File

1. As described in [Request Syntax](#request-syntax), construct the API request:

```

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}?appid={API key}

```

where **{BULK_FILE_NAME}** is one of the following five files that contains current weather data:

|Seq.|Filename       |Number of Locations      |Updated by UTC Time|Notes
|:---|:--------------|:------------------------|:------------------|-----------------|
|1   |weather_14.json.gz| 22,635 cities        |1 time/hour (00:10, 01:10, 02:10,...)|For a list of all cities included in the file, see [Consolidated City List](https://bulk.openweathermap.org/sample/current.city.list.json.gz).|
|2   |weather_16.json.gz| 209,579 cities       |1 time/hour (00:20, 01:20, 02:20,...)|For a list of all cities included in the file, See [Extended City List](https://bulk.openweathermap.org/sample/city.list.json.gz).|
|3   |weather_zip.eu.json.gz| 153, 952 EU zip codes|1 time/hour (00:20, 01:20, 02:20,...)|
|4   |weather_zip.us.json.gz| 41,959 US zip codes|1 time/hour (00:20, 01:20, 02:20,...)|
|5   |weather_zip.uk.json.gz| 15,225 US zip codes|1 time/hour (00:20, 01:20, 02:20,...)|

2. Unpack the downloaded file by using any suitable archiver software. You will then have a JSON or CSV formatted file that is ready to use.

> All bulk files are available in both JSON and CSV formats. Filenames in the above table are relevant for JSON format. To download files in CSV format, change **json** to **csv** in the filename. For example, the **JSON** filename is **weather_16.json.gz**, and the **CSV** filename for the same data is **weather_16.csv.gz**.

3. To download updated weather data, repeat steps #1-2 at the times indicated in the column, **Updated by UTC Time**, by the table in step #1. 
   Weather data is updated in these files on a regular basis.

### Get Forecasted Weather Data in Bulk

### Description

You can retrieve and download updated forecasted weather data for numerous cities and zip code areas in Europe, England, and the United States in JSON or CSV file formats. 

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}

### Request Syntax

```

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}?appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------| 
|`{BULK_FILE-NAME}`|Filename of the file that contains forecasted weather data for the bulk list of locations you want. |number|required|For the list of files, see [Forecast bulks](https://openweathermap.org/bulk#forecasts).   |                                                                         
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|        |

### Sample Request

```

https://bulk.openweathermap.org/snapshot/hourly1h_zip.eu.json.gz?appid={API key}

```

### Download the Bulk File

1. As described in [Request Syntax](#request-syntax), construct the API request:

```

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}?appid={API key}

```

where **{BULK_FILE_NAME}** is one of the following five files that contains forecasted weather data:

|Seq.|Filename       |Number of Locations      |Updated by UTC Time|Notes
|:---|:--------------|:------------------------|:------------------|-----------------|
|1   |hourly1h_14.json.gz| 22,635 cities        |4 times/day (03:00, 09:00, 15:00, 21:00)|For a list of all cities included in the file, see [Consolidated City List](https://bulk.openweathermap.org/sample/current.city.list.json.gz).|
|2   |hourly1h_16.json.gz| 209,579 cities       |4 times/day (03:00, 09:00, 15:00, 21:00)|For a list of all cities included in the file, See [Extended City List](https://bulk.openweathermap.org/sample/city.list.json.gz).|
|3   |hourly1h_zip.eu.json.gz| 153, 952 EU zip codes|2 times/day (08:00, 20:00)|
|4   |hourly1h_zip.us.json.gz| 41,959 US zip codes|2 times/day (08:00, 20:00)|
|5   |hourly1h_zip.uk.json.gz| 15,225 US zip codes|2 times/day (08:00, 20:00)|

2. Unpack the downloaded file by using any suitable archiver software. You will then have a JSON or CSV formatted file that is ready to use.

> All bulk files are available in both JSON and CSV formats. Filenames in the above table are relevant for JSON format. To download files in CSV format, change **json** to **csv** in the filename. For example, the **JSON** filename is **hourly1h_14.json.gz**, and the **CSV** filename for the same data is **hourly1h_14.csv.gz**.

3. To download updated weather data, repeat steps #1-2 at the times indicated in the column, **Updated by UTC Time**, by the table in step #1. 
   Weather data is updated in these files on a regular basis.

### Get 7-day Archived Weather Data in Bulk

### Description

You can retrieve and download updated 7-day archived weather data (current and forecasted) for numerous cities and zip code areas in Europe, England, and the United States in JSON or CSV file formats. 

### Method

GET (see [HTTP Methods in OpenWeatherMap](#http-methods-in-openweathermap)).

### URL

https://bulk.openweathermap.org/archive/{BULK_FILE_NAME}

### Request Syntax

```

https://bulk.openweathermap.org/archive/{BULK_FILE_NAME}?appid={API key}

```

### Query Parameters

|Parameter      |Description                                                                              |Type  |Required|Notes
|:--------------|:----------------------------------------------------------------------------------------|:-----|:-------|--------| 
|`{BULK_FILE-NAME}`|Filename of the file that contains archived weather data for the bulk list of locations you want. |number|required|For the list of files, see [7-day archive of current and forecast weather bulks files](https://openweathermap.org/bulk#bulk_archive).   |                                                                         
|`appid`        |Your unique API key, which you can access on your account page.                          |string|required|        |

### Sample Request

```

https://bulk.openweathermap.org/archive/weather_zip_uk_011020_2000.csv.gz?appid={API key}

```

### Download the Bulk File

1. As described in [Request Syntax](#request-syntax), construct the API request:

```

https://bulk.openweathermap.org/snapshot/{BULK_FILE_NAME}?appid={API key}

```

where **{BULK_FILE_NAME}** is one of the files that contains a [7-day archive](https://openweathermap.org/bulk#bulk_archive) of current and forecast weather data.


2. Unpack the downloaded file by using any suitable archiver software. You will then have a JSON or CSV formatted file that is ready to use.

> All bulk files are available in both JSON and CSV formats. Filenames in the above table are relevant for JSON format. To download files in CSV format, change **json** to **csv** in the filename. For example, the **JSON** filename is **hourly1h_zip_eu_011025_2015.json.gz**, and the **CSV** filename for the same data is **hourly1h_zip_eu_011025_2015.csv.gz**.

3. To download updated weather data, repeat steps #1-2 at the times indicated in the column, **Available data per day, UTC time**, in the table on the page, [7-day archive of current and forecast weather bulks files](https://openweathermap.org/bulk#bulk_archive). Weather data is updated in these files on a regular basis.

