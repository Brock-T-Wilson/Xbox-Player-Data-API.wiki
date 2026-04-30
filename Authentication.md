# Authentication 🔐

_All requests to the Xbox Player Data API must be authenticated using an API key._


***

## API Key

_This API uses a mock API key for testing purposes._

**In Postman, the API key is stored as an environment variable:**

| Variable | Value |
|----------|----------|
| apiKey | demo-key-123 |

⚠️ _Note: This is a mock API. Authentication is included for realism, but the API key is not validated automatically._



## Authentication Scheme 

_Include your API key using the following header format:_

`Authorization: Bearer {{apiKey}}`

* `Authorization` — standard HTTP header
* `Bearer` — authentication scheme
* `{{apiKey}}` — your unique API credential

## Example Request

`GET /players/Player123`

`Host: https://c6ae3c92-866d-4a45-8f6a-df31306e0052.mock.pstmn.io`

`Authorization: Bearer {{apiKey}}`

## Using Postman

1. Open your request
2. Navigate to the Headers tab
3. Add the following header:

| Key | Value | 
|----------|----------|
| Authorization | Bearer YOUR_API_KEY | 


4. Send the request


## Error Handling

**401 - Unauthorized**

_Returned when authentication fails._

**Common causes:**

* Missing Authorization header
* Invalid or expired API key
* Incorrect format (missing Bearer)

**Example Error Response:**

{
  "error": "Unauthorized",
  "code": 401,
  "message": "Missing or invalid API key."
}

## Security Best Practices

* Keep your API key private
* Do not expose keys in public repositories
* Do not embed keys in client-side applications
* Rotate or regenerate keys if compromised

## Authentication Flow

1. Client sends request with Authorization header
2. Server validates the API key
3. If valid → request is processed
4. If invalid → 401 Unauthorized is returned

## Requirements

* All endpoints require authentication
* API keys must be passed using the Bearer scheme
* Unauthorized requests will not be processed


## Notes

* Authentication is required for every request
* There are no unauthenticated endpoints
* API keys act as the primary access control mechanism
