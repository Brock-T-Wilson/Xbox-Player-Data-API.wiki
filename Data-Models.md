# Data Models 📊

_This section defines the JSON data structures returned by the Xbox Player Data API._

_All responses are returned in JSON format._


***


## Player Model 

_Represents a player profile._

**Used in:**

* [Get Player Profile](Endpoints#get-player-profile)

* [Search Players](Endpoints#search-players)

<img width="538" height="200" alt="200 OK Player Profile" src="https://github.com/user-attachments/assets/43db06d7-f46f-4c77-a964-d584a68ae088" />



**Fields:**

| Field | Type | Description |
|----------|----------|----------|
| gamertag | String | Player's Display Name |
| xuid | String | Unique Xbox User ID |
| gamerscore | String | Total Achievement Points |
| country | String | Player's Region Code |


## Player Stats Model

_Represents player gameplay statistics._

**Used in:**

* [Get Player Stats](Endpoints#get-player-stats)

<img width="538" height="200" alt="200 OK Player Stats" src="https://github.com/user-attachments/assets/93a3c5d9-d131-4320-98e8-b52502afd917" />



**Fields:**

| Field | Type | Description |
|----------|----------|----------|
| gamertag | String | Player's Xbox Display Name |
| gamesPlayed | Integer | Total Number of Games Played |
| wins | Integer | Total Wins |
| losses | Integer | Total Losses |
| winRate | Number | Win Percentage |
| totalPlaytimeHours | Integer | Total Hours Played |


## Achievement Model

_Represents a single in-game achievement._

**Used in:**

* [Get Player Achievements](Endpoints#get-player-achievements)


<img width="538" height="300" alt="200 OK Player Achievements" src="https://github.com/user-attachments/assets/66eb9853-f0c2-4943-bfa9-771914b290c4" />


**Fields:**

| Field | Type | Description |
|----------|----------|----------|
| gamertag | String | Player's Xbox Display Name |
| achievements | Array | List of Achievement Objects |
| title | String | Achievement Name |
| description | String | Description of the Achievement |
| gamerscore | Integer | Points Awarded |
| unlocked | Boolean | Whether the Achievement is Unlocked |
| dateUnlocked | String | Date and Time the Achievement was Unlocked |



## Search Players Response

_Represents the response returned when searching for players._

**Used in:**

* [Search Players](Endpoints#search-players)


<img width="538" height="200" alt="200 OK Search Players" src="https://github.com/user-attachments/assets/a59248f1-c04a-4d94-9cfa-fd2eda2de415" />

**Fields:**

| Field | Type | Description |
|----------|----------|----------|
| results | Array | List of Matching Player Objects |
| count | Integer | Number of Players Returned |

_Each item in the "results" array follows the Player Model._

## Error Model 

_Represents an error response._ 

**Used in:**

* All endpoints


<img width="538" height="200" alt="400 Bad Request Player Profile" src="https://github.com/user-attachments/assets/d4a59729-d31a-421c-87c4-c019df99fbf1" />



**Fields:**

| Field | Type | Description |
|----------|----------|----------|
| error | Object | Container for Error Details |
| code | Integer | HTTP Status Code |
| message | String | Short Description of the Error |
| details | String | Additional Information About the Error |



## Notes 

* Field names match the Postman mock API examples
* Field names use camelCase where needed
* All timestamps use UTC in ISO 8601 format
* Error responses follow the same error model








