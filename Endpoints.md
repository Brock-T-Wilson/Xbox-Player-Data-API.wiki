# Endpoints 🔚

_This section defines all available endpoints for the Xbox Player Data API._

***

## Endpoint Overview

| Endpoint | Method | Description |
|----------|----------|----------|
| /players?gamertag={gamertag} | GET | Search for players |
| /players/{gamertag} | GET | Get player profile |
| /players/{gamertag}/stats | GET | Get player stats |
| /players/{gamertag}/achievements | GET | Get achievements |

## Base URL

_All endpoints use the following base URL:_

`https://{{baseUrl}}`


## Authentication 

_All requests include the following header:_

`Authorization: Bearer {{apiKey}}`


***


## Get Player Profile

| Method | Endpoint |
|----------|----------|
| GET | /players/{gamertag} |

**Description:**

Retrieves profile information for a specific player.

**Example Request:**

`GET {{baseUrl}}/players/Player123`

`Authorization: Bearer {{apiKey}}`

**200 OK Response:**

<img width="538" height="161" alt="200 OK Player Profile" src="https://github.com/user-attachments/assets/ee727eed-14cc-467a-9688-0e23daa25d4f" />

**Error Responses:**

| Code | Meaning |
|----------|----------|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

See [Error Handling](Error-Handling).



## Achievements 

GET Player Achievements

Method: GET

Endpoint: /players/{gamertag}/achievements

Description: Returns all achievements for a player.

Response: 


http methods (GET, POST, PULL, DELETE)


## Player Stats 

GET Player Stats

Method: GET

Endpoint: /players/{gamertag}/stats

Description: Retrieves gameplay statistics for a player. 

Response: 

## Error Response Format 

All errors follow a consistent structure:



## Design Notes 

* All timestamps use UTC (ISO 8601 format)
* Gamertags are case-insensitive
* XUID is the internal unique identifier
* All endpoints require authentication