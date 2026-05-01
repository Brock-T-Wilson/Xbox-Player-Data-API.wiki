# Authentication 🔐

_All requests to the Xbox Player Data API must be authenticated using an API key._

_This mock API uses Bearer token authentication. Clients must include a valid API key in the "Authorization" header._

***

## How Authentication Works

_This API uses Bearer Token authentication to authorize requests._

_Clients must include an API key in the_ `Authorization` _header of each request:_

`Authorization: Bearer {{apiKey}}`

When a request is sent:

1. The API receives the request with the Authorization header.
2. The API would validate the API key (in a production environment).
3. If valid → the request is processed.
4. If missing or invalid → a `401 Unauthorized` response is returned.

## Prerequisites

_Make sure your Postman environment is configured before sending requests._

* All endpoints require authentication
* API keys must be passed using the Bearer authentication scheme
* Requests without valid authentication will return "401 Unauthorized"

## API Key

_This API uses a mock API key for testing purposes._

**In Postman, the API key is stored as an environment variable:**

| Variable | Value |
|----------|----------|
| apiKey | demo-key-123 |

⚠️ _Note: This is a mock API. Authentication is included for realism, but the API key is not validated automatically._



## Authentication Scheme 

_Include your API key using the following header format:_

| Header | Value |
|----------|----------|
| Authorization | Bearer {{apiKey}} |

* `Authorization` — standard HTTP header
* `Bearer` — authentication scheme
* `{{apiKey}}` — your unique API credential

## Example Request

`GET {{baseUrl}}/players/Player123`

`Authorization: Bearer {{apiKey}}`

## Using Postman

**1. Open the Collection:**

Open the Xbox Player Data API collection in Postman.

**2. Create an Environment:**

Go to the Environment Settings and create a new environment and add the following variables:

| Variable | Value | 
|----------|----------|
| baseUrl | https://c6ae3c92-866d-4a45-8f6a-df31306e0052.mock.pstmn.io | 
| apiKey | demo-key-123 |

**3. Select the Environment:**

Select your environment from the dropdown in the top-right corner of Postman.

**4. Configure Authentication:**

Set authentication at the collection level:
* Go to the collection
* Open the Authorization tab
* Set Auth Type to `Bearer Token`
* Set the token to `{{apiKey}}`

_All request will now automatically include the API key._

**5. Send a Request:**

Open any request (e.g., Get Player Profile) and use:

`GET {{baseUrl}}/players/Player123`

Click Send to view the response.

⚠️ _Note: Responses will appear in the lower panel, including status code, response body, and response time._

**6. Testing Error Responses:**

You can simulate different responses using mock headers:

| Status | Header |
|----------|----------|
| 200 | `x-mock-response-code:` 200 |
| 400 | `x-mock-response-code:` 400 |
| 401 | `x-mock-response-code:` 401 |
| 404 | `x-mock-response-code:` 404 |
| 500 | `x-mock-response-code:` 500 |


## Error Handling

**401 - Unauthorized**

_Indicates that authentication is missing or improperly formatted._

⚠️ _Note: This is a mock API. The 401 response is simulated and not automatically enforced._


**Common causes:**

* Missing `Authorization` header
* Incorrect header format (missing `Bearer`)
* Invalid API key (simulated for documentation purposes)


**Example Error Response:**

<img width="538" height="161" alt="401 Unauthorized Player Profile" src="https://github.com/user-attachments/assets/f72ef78a-1f5b-49fd-9865-8eedbe106553" />


## Authentication Flow

1. Client sends request with Authorization header
2. The server would validate the API key
3. If valid → request is processed
4. If invalid → 401 Unauthorized is returned


## Notes

* Authentication is expected for every request
* All endpoints are designed to require authentication
* API keys act as the primary access control mechanism

## Security Best Practices

* Keep your API key private
* Do not expose keys in public repositories
* Do not embed keys in client-side applications
* Rotate or regenerate keys if compromised


## Mock API Behavior

_This API is powered by a Postman mock server._

* The API key is included for realistic documentation
* Authentication is not enforced automatically
* Any API key value can be used for testing


