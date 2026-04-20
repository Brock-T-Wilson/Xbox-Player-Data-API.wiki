# Getting Started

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

`https://api.xboxplayerdata.com/v1`

## Authentication 

_Every request must include an API key using the Authorization header._

**Header Format:**

`Authorization: Bearer YOUR_API_KEY`

## First Request

_Let's test the API by retrieving a player profile._

**Request:** 

`GET /players/Player123`

`Authorization: Bearer YOUR_API_KEY`



Example Response
Tools (Postman)