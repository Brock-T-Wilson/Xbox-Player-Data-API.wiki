## Error Handling ⚠️

_The Xbox Player Data API uses standard HTTP status codes to indicate the success or failure of a request._

_When a request fails, the API returns:_

* An appropriate HTTP status code

* A structured JSON error response


***



## Status Codes

| Code | Meaning | 
|----------|----------|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error | 


## How to handle errors

_When working with the API:_

1. Check the status code
2. Read the error message
3. Fix the request and retry


## Error Response Format

_This is the standard format for all error responses returned by the API._


<img width="538" height="200" alt="Format Player Profile" src="https://github.com/user-attachments/assets/756d30eb-4fd5-40ca-818a-7a00fa3fb1b9" />



## Code Types

**200 OK - Success**

_Player profile retrieved successfully._

**Example:**


<img width="538" height="200" alt="200 OK Player Profile" src="https://github.com/user-attachments/assets/6e63ceaa-0d01-4c78-bef1-64b38d0a5136" />


***



**400 - Bad Request**

_The request was invalid or malformed._

* Missing required parameters 
* Incorrect request format 
* Invalid data types

**Example:**

<img width="538" height="200" alt="400 Bad Request Player Profile" src="https://github.com/user-attachments/assets/baf61af1-0cd6-463d-9598-813d7bb357ee" />




***


**401 - Unauthorized**

_Authentication failed or was not provided._

* Missing Authorization Header
* Invalid API Key
* Incorrect Bearer Format

**Example:**

<img width="538" height="200" alt="401 Unauthorized Player Profile" src="https://github.com/user-attachments/assets/0d12cb89-f230-4971-98d2-8acb085a664b" />



***


**404 - Not Found**

_The requested resource does not exist._

* Gamertag not found
* Incorrect endpoint

**Example:**


<img width="538" height="200" alt="404 Not Found Player Profile" src="https://github.com/user-attachments/assets/72668e9c-60c5-4541-9701-70407cd6f37d" />


***



**500 - Internal Server Error**

_An unexpected error occurred on the server._

**Example:**

<img width="538" height="200" alt="500 Internal Server Error Player Profile" src="https://github.com/user-attachments/assets/1730de74-9b48-402b-8424-b21141377fe1" />



***

## Testing Error Responses

_This mock API allows simulation of success and error responses using custom headers, enabling developers to test different scenarios without a live backend._

**How It Works:**

_Include the following header in your request:_

| Key | Value |
|----------|----------|
| ``x-mock-response-code`` | <status_code> |

_The mock server will return the corresponding response example for that status code._

**Example:**

<img width="538" height="200" alt="Screenshot 2026-04-30 133225" src="https://github.com/user-attachments/assets/3082c9bb-7955-430f-a9a2-dea7455d65f2" />


**Response:**

<img width="538" height="200" alt="Screenshot 2026-04-30 133138" src="https://github.com/user-attachments/assets/bcf7374d-d872-4c85-ae14-61e2cf9c577d" />


## Best Practices

* Always validate input before sending requests
* Ensure authentication is included
* Handle errors gracefully in your application
* Log error responses for debugging




## Notes

* All error responses are returned in JSON format
* Error messages are designed to be human-readable
* Status codes follow standard HTTP conventions
* The `x-mock-response-code` header overrides the default response
* The request URL must exactly match a saved request in the collection
* If no match is found, a `404 mockRequestNotFoundError` will be returned
* All responses are based on saved examples in the collection

## Common Issues

**Receiving 404 Not Found instead of expected response:**

* Ensure the request path matches exactly (including casing)
* Verify the request exists in the collection
* Confirm the correct HTTP method (GET)

**Header not working:**

* Make sure the header name is exactly: `x-mock-response-code`
* Ensure the header is enabled (checkbox checked in Postman)

***
