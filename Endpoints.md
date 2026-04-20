# Endpoints 🔚

_This section defines all available endpoints for the Xbox Player Data API._

All endpoints use the base URL:

`https://api.xboxplayerdata.com/v1`


***


## Authentication 🔐

All endpoints require an API key:

`Authorization: Bearer YOUR_API_KEY`

## Player Profile 👤

Gamertag

Achievements

Stats

## Achievements 🏆

GET Player Achievements

Method: GET

Endpoint: /players/{gamertag}/achievements

Description: Returns all achievements for a player.

Response: 


http methods (GET, POST, PULL, DELETE)


## Player Stats 📊

GET Player Stats

Method: GET

Endpoint: /players/{gamertag}/stats

Description: Retrieves gameplay statistics for a player. 

Response: 

## Error Response Format ⚠️

All errors follow a consistent structure:



## Design Notes 📝

* All timestamps use UTC (ISO 8601 format)
* Gamertags are case-insensitive
* XUID is the internal unique identifier
* All endpoints require authentication