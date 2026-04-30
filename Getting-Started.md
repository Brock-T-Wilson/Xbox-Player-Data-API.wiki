# Getting Started 🎬

_Welcome to the Xbox Player Data API. This guide will help you make your first successful request using Postman._


***


## What does this API do?

_The Xbox Player Data API allows you to retrieve:_

* Player Profiles
* Achievements
* Gameplay Statistics

## What is Postman?  
<img width="250" height="97" alt="Postman LOGO" src="https://github.com/user-attachments/assets/917e04d4-0c05-4d8e-bf93-42e4f0ccb48f" />


_Postman is a collaborative API platform used by developers to design, build, test, and manage the entire lifecycle of APIs. To use this platform you can visit www.postman.com in your web browser and/or download the desktop app from this page._ _This will be our platform of choice for this project._

## Base URL

_All requests start with this base URL:_

`{{baseUrl}}`

In this project, `{{baseUrl}}` is configured in Postman as:

`https://c6ae3c92-866d-4a45-8f6a-df31306e0052.mock.pstmn.io`

## Authentication 

_This API uses Bearer Token authentication._

**Include the following header with every request:**

`Authorization: Bearer {{apiKey}}`

**In Postman, this is configured at the collection level using:**

* "Auth type: Bearer Token"
* "Token: {{apiKey}}"

**Example environment variable:**

apiKey = demo-key-123

⚠️ _Note: Since this is a mock API, the API key is not validated. Any value can be used for testing purposes._

## First Request

_Let's test the API by retrieving a player profile._

**Request:** 

`GET {{baseUrl}}/players/Player123`

`Authorization: Bearer {{apiKey}}`

*Example Response: (200 OK)*

<img width="538" height="161" alt="200 OK Player Profile" src="https://github.com/user-attachments/assets/dff25114-c870-4d3c-9b6c-c97d3438c214" />


