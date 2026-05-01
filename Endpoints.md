# Endpoints 🔚

_This section defines all available endpoints for the Xbox Player Data API._

_All endpoints use the base URL and require authentication._

***

## Endpoint Overview

| Endpoint | Method | Description |
|----------|----------|----------|
| `/players?gamertag={gamertag}` | `GET` | Search for players |
| `/players/{gamertag}` | `GET` | Get player profile |
| `/players/{gamertag}/stats` | `GET` | Get player stats |
| `/players/{gamertag}/achievements` | `GET` | Get achievements |

## Base URL

_All endpoints use the following base URL:_

`https://{{baseUrl}}`


## Authentication 

_All requests must include the following header:_

`Authorization: Bearer {{apiKey}}`


***

## Search Players

| Method | Endpoint |
|----------|----------|
| `GET` | `/players?gamertag={gamertag} `|


**Description:**

_Searches for players by [gamertag](Glossary#gamertag)._

**Example Request:**

`GET {{baseUrl}}/players?gamertag=Player123`

`Authorization: Bearer {{apiKey}}`

**200 OK Response:**

_Uses the [Search Players Response](Data-Models#search-players-response)._

<img width="538" height="200" alt="200 OK Search Players" src="https://github.com/user-attachments/assets/1c61d1eb-f35a-4c26-8538-fa7d52a3c7db" />

**Error Responses:**

| Code | Meaning |
|----------|----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

See [Error Handling](Error-Handling).


***


## Get Player Profile

| Method | Endpoint |
|----------|----------|
| `GET` | `/players/{gamertag}` |

**Description:**

_Retrieves profile information for a specific player._

**Example Request:**

`GET {{baseUrl}}/players/Player123`

`Authorization: Bearer {{apiKey}}`

**200 OK Response:**

_Uses the [Player Model](Data-Models#player-model)._

<img width="538" height="200" alt="200 OK Player Profile" src="https://github.com/user-attachments/assets/ee727eed-14cc-467a-9688-0e23daa25d4f" />

**Error Responses:**

| Code | Meaning |
|----------|----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

See [Error Handling](Error-Handling).


***


## Get Player Stats

| Method | Endpoint |
|----------|----------|
| `GET` | `/players/{gamertag}/stats` |

**Description:**

_Returns gameplay statistics for a specific player._

**Example Request:**

`GET {{baseUrl}}/players/Player123/stats`

`Authorization: Bearer {{apiKey}}`

**200 OK Response:**

_Uses the [Player Stats Model](Data-Models#player-stats-model)._


<img width="538" height="200" alt="200 OK Player Stats" src="https://github.com/user-attachments/assets/fa137338-cc35-4d17-acac-b6aeb7452aa5" />


**Error Responses:**

| Code | Meaning |
|----------|----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

See [Error Handling](Error-Handling)


***


## Get Player Achievements

| Method | Endpoint |
|----------|----------|
| `GET` | `/players/{gamertag}/achievements` |

**Description:**

_Returns achievements for a specific player._

**Example Request:**

`GET {{baseUrl}}/players/Player123/achievements`

`Authorization: Bearer {{apiKey}}`

**200 OK Response:**

_Uses the [Player Achievements Response](Data-Models#players-achievement-response)._

<img width="538" height="250" alt="200 OK Player Achievements" src="https://github.com/user-attachments/assets/e3e67e62-8ac1-4bb4-9ceb-347c9a0fdc62" />

**Error Response:**

| Code | Meaning |
|----------|----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

See [Error Handling](Error-Handling).


***


## Error Response Format 

_All error responses follow a consistent JSON structure:_ 

_Error responses use the [Error Model](Data-Models#error-model)._


<img width="538" height="200" alt="Format Player Profile" src="https://github.com/user-attachments/assets/c3077b0f-8508-456a-97a3-26a7ff9b4ea2" />

**Fields:**

* code - HTTP status code (e.g., 400, 401, 404, 500)
* message - brief, human-readable explanation of the error
* details - additional information to help debug the issue

⚠️ _Note: Error responses are simulated in this mock API using Postman._


***


## Notes

* All requests require authentication
* All responses are returned in JSON format
* Error responses follow a consistent structure