# Concepts 🧠

_This section explains the core concepts behind the Xbox Player Data API._

***

## Requests and Responses

_The API follows a request-response model._

* A client sends a request to an endpoint
* The API processes the request
* A response is returned in JSON format

**Example Flow:**

Client ➡️ API ➡️ Response


## HTTP Methods

_The API uses standard HTTP methods to define actions._

| Method | Purpose |
|----------|----------|
| GET | Retrieve Data |
| POST | Create Data (not used in this API) |
| PUT | Replace Data (not used) |
| PATCH | Update Data (not used) |
| DELETE | Remove Data (not used) |

 _This API primarily uses GET requests for data retrieval._

## Endpoints

_An endpoint is a specific path used to access data._

**Example:**

`/players/{gamertag}`

* /players ➡️ resource
* {gamertag} ➡️ parameter


## Path Parameters

**Example:**

`/players/Player123`

* Player123 replaces {gamertag}
* This lets you request different players

## Authentication Concepts

_All requests require authentication using an API key._

* Sent in the Authorization header
* Uses the Bearer token format

`Authorization: Bearer YOUR_API_KEY`

_For full details, see [Authentication](Authentication)_

