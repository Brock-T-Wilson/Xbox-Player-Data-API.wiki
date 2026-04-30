# Data Models 📊

_This section defines the data structures returned by the Xbox Player Data API._

_All responses are formatted in JSON._


***


## Player Model 

_Represents a player profile._


**Properties:**

| Field | Type | Description |
|----------|----------|----------|
| Gamertag | String | Player's Display Name |
| XUID | String | Unique Xbox User ID |
| Gamerscore | String | Total Achievement Points |
| Country | String | Player's Region Code |
| ProfilePicture | String | URL to Player Avatar |


## Player Stats Model

_Represents player gameplay statistics._


**Properties:**

| Field | Type | Description |
|----------|----------|----------|
| GamesPlayed | Integer | Total Number of Games Played |
| Wins | Integer | Total Wins |
| Losses | Integer | Total Losses |
| WinRate | Number | Win Percentage |
| TotalPlaytimeHours | Integer | Total Hours Played |


## Achievement Model

_Represents an in-game achievement._


**Properties:**

| Field | Type | Description |
|----------|----------|----------|
| Title | String | Achievement Name |
| Description | String | Description of the Achievement |
| Game | String | Game the Achievement Belongs To |
| Gamerscore | Integer | Points Awarded |
| Unlocked | Boolean | Whether the Achievement is Unlocked |
| UnlockedAt | String (date-time) | Timestamp of Unlock |


## Search Players Response



## Error Model 

_Represents an error response._ 

**Properties:**

| Field | Type | Description |
|----------|----------|----------|
| Error | String | Error Types |
| Code | Integer | HTTP Status Code |
| Message | String | Description of the Error |


## Notes 

* All timestamps use ISO 8601 format (UTC)
* All numeric values are base-10 integers unless specified  
* Fields may be omitted if data is unavailable








