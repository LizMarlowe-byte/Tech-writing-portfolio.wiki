:warning: **DISCLAIMER**  
This API guide is based on a real commercial API and was created exclusively for portfolio purposes. Certain details have been adapted to showcase technical writing best practices and might not represent the API's current or complete functionality. For comprehensive, accurate and up-to-date information, refer to the official project repository and documentation for the API.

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

_Spotify_ is a leading digital audio streaming service that gives you access to millions of songs, podcasts, and videos. Spotify is accessible for free with ads or through a paid Premium plan for ad-free listening, offline downloads, and higher audio quality. It allows users to create playlists, discover new music, and listen using various devices, including phones, computers, and tablets.

The _Spotify Web API_ allows developers to build applications that interact with Spotify's music data and features, allowing them to retrieve music information, manage playlists, control playback, and access user data through standard web requests (RESTful). It provides access to Spotify's catalog (including artists, albums, and tracks), and user features, using authorization flows like Client Credentials for app data and Authorization Code for user-specific actions.

## Common Use Cases

- **Access catalog information**: Developers can retrieve metadata about artists, albums, tracks, and podcasts, including cover art, release dates, popularity ratings, and links to 30-second audio previews.

- **Create music statistics trackers**: Third-party websites can analyze a user's listening habits and display their top tracks, artists and listening history.

- **Automate playlist generation**: Applications can automatically create new playlists, add or remove items, reorder tracks, and even upload custom cover images.

- **Create collaborative playlists**: Applications can facilitate the creation of shared playlists for events like parties or weddings, where multiple users can contribute songs.

- **Control playback**: Applications can control the playback state (play, pause, skip, or seek), manage the playback queue, and transfer playback between different Spotify Connect devices (like speakers or a phone).

- **Display profile data**: Users can authorize third-party web applications to display their personal profile information and playlists.

## Technical Details

- Resource-oriented endpoints under **https://api.spotify.com/v1/**, such as /albums, /artists, /tracks, and /playlists.
- Supports standard HTTP methods: GET, POST, PUT, DELETE (204 responses when applicable).
- Exchanges data in UTF‑8 encoded JSON. Responses contain metadata for artists, tracks, playlists, playback state, etc.
- Uses JSON exclusively; XML/HTML not natively supported.
- For authentication and authorization, utilizes OAuth 2.0 with multiple flows, and requires the `Bearer` header with an access token.

---

## Base URL

All API requests are made to the following base URL. When constructing requests, append the endpoint paths to this root URL. For security, the API is served over **HTTPS**, and all endpoints are versioned.

**Production:**

```

https://api.example.com

```

**Sandbox (for testing):** 

```

https://sandbox.api.example.com

```

---

## Authentication

Describe the authentication method(s) used for the API, such as an API key, OAuth, or Bearer token.

**Example 1:**
The {Name of API} uses [API keys](#get-an-api-key) to authenticate requests. All API requests must be made over HTTPS. Calls made over plain HTTP and API requests without authentication will fail.

**Example 2:**
All requests require a **Bearer token** in the `Authorization` header. All API requests must be made over HTTPS. Calls made over plain HTTP and API requests without an `Authorization` header will fail.

**Header:**
```
Authorization: Bearer <YOUR_TOKEN>
```

Include:
- `Authorization` header on every request
- `Content-Type: application/json` for requests with JSON bodies
- `Accept: application/json` to request JSON responses

To obtain a token, refer to your account or developer portal. Tokens typically have an expiration. Handle refresh per your authentication system.

---

## Rate Limits

A rate limit is the number of requests the API can receive in a specific time period. Rate limiting ensures efficient API performance and prevents abuse. Once the limit is reached, API requests from the client will fail.

**Example 1:**

The rate limits are different, depending on whether you are an authenticated or unauthenticated user:

- Rate limit for _authenticated_ users: You can use a personal access token to make API requests. Additionally, you can authorize an OAuth app to make API requests on your behalf. When using a personal access token, you have a personal rate limit of 6,000 requests per hour. Requests made on your behalf have a higher rate limit of 16,000 requests per hour.
  
- Rate limit for _unauthenticated_ users: You can only make unauthenticated requests if you are only retrieving public data. The primary rate limit for unauthenticated requests is 50 requests per hour.

**Example 2:**

Default quota: 100 requests per minute per token (unless otherwise configured)

### Rate Limit Headers

These headers are included in every response to help you monitor your current quota and plan retries if needed.

- `X-RateLimit-Limit`: Total quota
- `X-RateLimit-Remaining`: Remaining quota in the current window
- `X-RateLimit-Reset`: UNIX timestamp when the window resets

### Example 429 Error Response:**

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

Pagination allows you to retrieve large sets of data in smaller, manageable chunks by using specific parameters to limit the amount of data sent in each API response. 

{Describe pagination for the specific API.}

For example:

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

To get started using the <Name of API>, do the following:

- [Set up your account](#set-up-your-account)
  
- [Get an API Key](#get-an-api-key)

### Set up your account
{Describes how to set up your account, either free or fee-based, in order to use the API.}

### Get an API key
{Describes how to get an API key.}

---

## Tutorial: {Name of Tutorial}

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

# API Reference

The API Reference provides detailed information about each API request, grouped by collection:

- [API Collection 1](#api-collection-1)
- [API Collection 2](#api-collection-2)
- [API Collection 3](#api-collection-3)

## API Request Details

Each API request includes the following data:

- Description or purpose of the API request
- HTTP method (GET for all OpenWeatherMap API requests)
- URL
- Request syntax
- Query parameters
- Sample request
- Sample response
- Response elements

## API Collection 2

API requests related to {describe what the requests are used for}. For example: API requests related to obtaining and managing access tokens.

### API Requests:

- [API Request 1](#api-request-1)
- [API Request 2](#api-request-2)
- [API Request 3](#api-request-3)

### API Request 1

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

### API Request 2

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

### API Request 3

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

## API Collection 1

API requests related to {describe what the requests are used for}. For example: API requests related to obtaining and managing access tokens.

### API Requests:

- [API Request 1](#api-request-1)
- [API Request 2](#api-request-2)
- [API Request 3](#api-request-3)

### API Request 1

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

### API Request 2

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|

### API Request 3

{Goal of the function.} For example: _Generate an access token for API requests._

### Method: {Method, such as GET, POST, PUT, DELETE, etc.}

### URL: {URL, in the format: https: / / {domain} / resources. Example: _https://api.example.com/v1/auth/token_}  

### Request Syntax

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

### Query Parameters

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

### Sample Request (JSON)

```json

Method http(s)://{domain}/resources?query1=value1&query2=value2

```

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

### Response Elements

|Element        |Description|Type    |Notes|
|:--------------|:----------|:-------|-----| 
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|
|{Text}         |{Text}     |{Text}  |{Text}|




