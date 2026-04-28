## Error Handling ⚠️

The Xbox Player Data API uses standard HTTP status codes to indicate the success or failure of a request.

When a request fails, the API returns:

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



## Error Response Format



{
  "error": "Error type",
  "code": 400,
  "message": "Detailed explanation of the error."
}


## Error Types

200 OK - Success

Player profile retrieved successfully.

**Example:**

<img width="538" height="161" alt="200 OK Success Error " src="https://github.com/user-attachments/assets/06350aac-1d63-4a17-90b3-4ac090b6663b" />


400 - Bad Request

The request was invalid or malformed.

* Missing required parameters 
* Incorrect request format 
* Invalid data types

**Example:**


<img width="538" height="161" alt="Screenshot 2026-04-28 150738" src="https://github.com/user-attachments/assets/3ca01b52-d6f0-4d0a-a1ea-9e2937e136c1" />



401 - Unauthorized

Authentication failed or was not provided.

* Missing Authorization Header
* Invalid API Key
* Incorrect Bearer Format

**Example:**

<img width="538" height="161" alt="Screenshot 2026-04-28 152008" src="https://github.com/user-attachments/assets/a881196c-d7cf-49d2-8305-31614db3247a" />



404 - Not Found

The requested resource does not exist.

* Gamertag not found
* Incorrect endpoint

**Example:**

{
  "error": "Not Found",
  "code": 404,
  "message": "Player not found."
}



500 - Internal Server Error

An unexpected error occurred on the server.

**Example:**

{
  "error": "Internal Server Error",
  "code": 500,
  "message": "An unexpected error occurred."
}



## How to handle errors

When working with the API:

1. Check the status code
2. Read the error message
3. Fix the request and retry


## Best Practices

* Always validate input before sending requests
* Ensure authentication is included
* Handle errors gracefully in your application
* Log error responses for debugging



## Notes

* All error responses are returned in JSON format
* Error messages are designed to be human-readable
* Status codes follow standard HTTP conventions
