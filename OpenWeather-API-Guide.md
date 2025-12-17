:warning: **DISCLAIMER**  
This API guide is based on a real open-source application and was created exclusively for portfolio purposes. Some content has been modified to showcase technical writing best practices and might not represent the API's current functionality. For accurate and up-to-date information, refer to the official project repository and documentation for the API.


| Field       | Example JSON Value                          |
|-------------|---------------------------------------------|
| `coord`     | ```json
{ "lon": -0.1257, "lat": 51.5085 }
``` |
| `weather`   | ```json
[ { "description": "light rain" } ]
``` |
| `main`     | `main`      | ```json
{ "temp": 12.34, "humidity": 81 }


***

# Table of Contents

1. [Overview](#overview)
2. [Base URL](#base-URL)
3. [Authentication](#authentication)
4. [Rate Limits](#rate-limits)
5. [Status and Error Codes](#status-and-error-codes)
6. [Pagination](#pagination)
7. [Getting Started](#getting-started)
8. [Tutorials](#tutorials)
9. [API Reference](#api-reference)

---

## Overview

The _OpenWeatherMap_ API allows you to retrieve comprehensive weather data sourced from global and local models, satellites, radars, and weather stations. You can use the OpenWeatherMap API to get the current weather data for any location, a four-day hourly forecast, a 16-day daily forecast, and a bulk list of a variety of weather forecasts in multiple locations.

The OpenWeatherMap API is organized around REST. It has resource-oriented URLs, form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and authentication. Data is available in JSON, XML, or HTML formats.

---

## Base URL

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

## Authentication

The OpenWeatherMap API uses [API keys](#get-an-api-key) to authenticate requests. All API requests must be made over HTTPS. Calls made over plain HTTP and API requests without authentication will fail.

### Headers

Instead of using a dedicated header for authentication, you can enter your API key as a query parameter in requests.

For example:

```

GET https://api.openweathermap.org/data/2.5/weather?q=Boulder&appid=<YOUR_API_KEY>

```

Where **appid=<YOUR_API_KEY>** is your dedicated API key.

---

## Rate Limits

A rate limit is the number of requests the API can receive in a specific time period. Rate limiting ensures efficient API performance and prevents abuse. Once the limit is reached, API requests from the client will fail.

For authenticated users, the rate limit for the OpenWeatherMap API is 100 requests per minute per token (unless otherwise configured).

### Rate Limit Headers

These headers are included in every response to help you monitor your current quota and plan retries if needed.

- `x-ratelimit-limit`: Maximum number of requests that you can make per hour.
- `x-ratelimit-remaining`: Number of requests remaining in the current rate limit window.
- `x-ratelimit-used`: Number of requests you have made in the current rate limit window.
- `x-ratelimit-reset`: Time at which the current rate limit window resets, in UTC epoch seconds.

### Example 429 Error Response

```json
{
  "error": {
    "code": "rate_limited",
    "message": "Too many requests. Try again later.",
    "retry_after": 30,
    "request_id": "req_xR72m3"
  }
}
```

---

## Status and Error Codes
Errors and statuses are returned with appropriate HTTP status codes and a structured JSON body.

### Example: JSON Error Response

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

### Common HTTP Status Codes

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

## Pagination

Pagination allows you to retrieve large sets of data in smaller, manageable chunks. For the OpenWeatherMap API, you can use `limit` and `page` or cursor-based navigation in your requests to retrieve a smaller dataset.

### Offset Pagination

In the request, specify a limit (number of items per page) and an offset or page number. For example, you can use the query parameters **limit=50&page=2** to limit the response to 50 items a page, starting with page 2.

**Request:** 

```

GET /v1/widgets?limit=50&page=2

```

**Response:**

```json
{
  "items": [
    { "id": "w_12345", "name": "Example Widget" }
  ],
  "page": 2,
  "limit": 50,
  "total": 317
}
```

### Cursor pagination

In the request, specify a cursor or token representing a position in the dataset. You pass the cursor to get to the next page. For example, you can use the query parameters **limit=50&cursor=c_abc** to limit the response to 50 items a page, starting with the position c_abc in the dataset.

**Request:** 

```

GET /v1/widgets?limit=50&cursor=c_abc

```

**Response:**

```json
{
  "items": [
    { "id": "w_12345", "name": "Example Widget" }
  ],
  "next_cursor": "c_def",
  "prev_cursor": "c_xyz"
}

```

---

## Getting Started

Create an account, which generates your API key. You can create additional API keys on your account page, and edit, delete, or deactivate your keys. To test that you're all set up with OpenWeatherMap, use your API key and test it with curl using the Current Weather Data endpoint.

**Topics**:

- [Create an account](#create-an-account)
- [Create more API keys](#create-more-api-keys)
- [Get started using the OpenWeatherMap API](#get-started-using-the-OpenWeather-API)

### Create an account

To get started using the OpenWeatherMap API, create an account. Upon account creation, the system generates your API key.

**Procedure**:

1. Go to the OpenWeatherMap [Create New Account](https://home.openweathermap.org/users/sign_up) page.

2. On the **Create New Account** page, fill in your username, email address, and password.

3. Select **Create Account**.

4. On the next page, complete the **Company** and **Purpose** fields and select **Save**.

5. From your email account, select to verify your email address.

   After your email address has been successfully confirmed, you will receive another email with your API key and a link to your account.

6. Access your [account page](https://home.openweathermap.org/api_keys).

---

![OpenWeatherMap Account Page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/OpenWeather_1.png "OpenWeatherMap Account Page")

---

> **Note:** Always make sure to use your API key in every API call.


### Create more API keys

When you created your account, the OpenWeatherMap API generated a default API key for you. If needed, you can create additional API keys.

**Procedure**:

1. Access your [account page](https://home.openweathermap.org/api_keys).

2. In the **Create key** field, enter an API key name for the new API key you want to create.

3. Select **Generate**.

   The system adds the new API key to your account. You can edit, delete, or deactivate any API key on this page.

---

![Add API Key](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/OpenWeather_2a.png "Add API Key")

---

### Get started using the OpenWeatherMap API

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

## Tutorials

### {Tutorial Title, such as Add Your First User to the Database}

**Introduction**

{Describe the goal of the tutorial. For example: _This tutorial describes how to set up your authentication, send a `POST` request, and verify that a new user has been successfully added to your database._)

**Prerequisites**

{Define what the user needs before starting, with a link to the necessary tools or resources. For example: _1. An API Key (obtain from your developer dashboard). 2. A command-line tool like curl or an API client like Postman._}

**Step 1: {Title of Step 1}. For example: _Authenticate Your Request_.**

Set up the `Authorization` header to `Bearer YOUR_API_KEY.`:

```

Authorization: Bearer YOUR_API_KEY

```

**Step 2: {Title of Step 2}. For example: _Format the Request Body_.**

Create a JSON object with required user details:

```json
{
   "name": "Jane Doe",

  "email": "jane@example.com"
}
```

**Step 3: {Title of Step 3}. For example: _Structure and Send the Request_.**

Use curl to send the POST request to the endpoint:

```

curl -X POST https://api.example.com/v1/users \

-H "Authorization: Bearer YOUR_API_KEY" \

-H "Content-Type: application/json" \

-d '{

      "name": "Jane Doe",

      "email": "jane@example.com"
}'

```

**Step 4: {Title of Step 4}. For example: _Verify the response_.**

Verify that the response is successful. 

A successful response returns a 201 Created status code and a JSON object containing the new user's ID:

```json
{

   "id": "user_abc123",
   "name": "Jane Doe",
   "email": "jane@example.com"
}

```

**Next Steps**

{Include a link to the next logical task, or to more complex functionality.}

---

## API Reference

The API Reference provides detailed information about each endpoint, grouped by functionality. Each endpoint includes query parameters, request and response formats, and example payloads.

### Note On HTTP Methods in OpenWeatherMap 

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

## Endpoints by Function

- [Function 1](#Function-1)
- [Function 2](#Function-2)
- [Function 3](#Function-3)

## Function 1, such as Managing Access Tokens

Endpoints related to {describe what the endpoints are used for}. For example: _Endpoints related to obtaining and managing access tokens._

**Endpoints:**

- [{Method}{Endpoint}](#-{Method]-{Endpoint])
- [{Method}{Endpoint}](#-{Method]-{Endpoint])
- [{Method}{Endpoint}](#-{Method]-{Endpoint])


### {Method}{Endpoint} Example: POST /v1/auth/token

**Description:** {Goal of the function.} For example: _Generate an access token for API requests._

**Method:** {Method, such as GET, POST, PUT, DELETE, etc.}

**URL:** {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Sample Request

```
Method http(s)://{domain}/resources?query1=value1&query2=value2

Header1: Value1

Header2: Value2

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```curl

curl -X POST "https://api.example.com/v1/auth/token" \
  -H "Content-Type: application/json" \
  -d '{ "client_id": "<ID>", "client_secret": "<SECRET>" }'

```

## Query Parameters

|Parameter      |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |Valid values include:<ul><li>**Value**:{Description of value}</li><li>**Value**:{Description of value}</li><li>**Value**: {Description of value}</li></ul>

## Headers

|Header Name    |Description|Required|Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

## POST or PUT Body

|Element        |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|

## Sample Response

```json

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```json

{
  "access_token": "abc123",
  "expires_in": 3600
}

```

## Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|


### {Method}{Endpoint} Example: GET /v1/auth/token

**Description:** {Goal of the function.} For example: _Get a list of access tokens for API requests._

**Method:** {Method, such as GET, POST, PUT, DELETE, etc.}

**URL:** {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/tokens_}  

### Sample Request

```
Method http(s)://{domain}/resources?query1=value1&query2=value2

Header1: Value1

Header2: Value2

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```curl

curl -X POST "https://api.example.com/v1/auth/tokens" \
  -H "Content-Type: application/json" \
  -d '{ "client_id": "<ID>", "client_secret": "<SECRET>" }'

```

## Query Parameters

|Parameter      |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |Valid values include:<ul><li>**Value**:{Description of value}</li><li>**Value**:{Description of value}</li><li>**Value**: {Description of value}</li></ul>

## Headers

|Header Name    |Description|Required|Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

## POST or PUT Body

|Element        |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|

## Sample Response

```json

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```json

{
  "list_of_access_tokens": "abc123", "fgh876", "iuh243"
  "expires_in": 3600
}

```

## Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

## Function 2, such as Managing Widgets
---
Endpoints related to {describe what the endpoints are used for}. For example: _Endpoints for creating, retrieving, updating and deleting widgets._

**Endpoints:**

- [{Method}{Endpoint}](#-{Method]-{Endpoint])
- [{Method}{Endpoint}](#-{Method]-{Endpoint])
- [{Method}{Endpoint}](#-{Method]-{Endpoint])

### {Method} {Endpoint} Example: POST /v1/widgets

**Description:** {Goal of the function.} For example: Creates a new widget.

**Method:** {Method, such as GET, POST, PUT, DELETE, etc.}

**URL:** {URL, in the format: https: / / {domain} / resources. Example: https://api.example.com/v1/widgets}  

### Sample Request

```
{Method} http(s)://{domain}/resources?query1=value1&query2=value2

Header1: Value1

Header2: Value2

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```
POST https://api.example.com/v1/widgets

{
  "name": "Example Widget",
  "metadata": {"color": "blue", "size": "medium" }
}

```

## Query Parameters

|Parameter      |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |Valid values include:<ul><li>**Value**:{Description of value}</li><li>**Value**:{Description of value}</li><li>**Value**: {Description of value}</li></ul>

## Headers

|Header Name    |Description|Required|Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

## POST or PUT Body

|Element        |Description|Type  |Required|Notes|
|:--------------|:----------|:-----|:-------|-----| 
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|
|{Text}         |{Text}     |{Text}|{Text}  |{Text}|

## Sample Response

```json

{

  "element1": "value1",
  
  "element2":  "value2"
  
}

```

Example:

```json

{
  "id": "w_12345",
  "name": "Example Widget",
  "metadata": { "color": "blue", "size": "medium" },
  "created_at": "2025-12-16T15:35:12Z"
}

```

## Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
