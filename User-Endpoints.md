# User Endpoints
 
## 1. **Get User Profile**
 
### Endpoint
`GET /users/me`
 
### Description
Returns user profile for the user.
 
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/users/me`](http://localhost:5556/users/me)
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/users/me' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3Njk5ODQxfQ.5Hk8sg7mutR7hQEMj9RcKW1A-lAReLRJPEBOIrObDJQ'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "User profile retrieved successfully",
    "data": {
        "email": "anish123@gmail.com",
        "mobile": "8306170476",
        "username": "anish"
    }
  }
  ```
- **401**: Unauthorized
  ```json
  {
    "code": 4003,
    "message": "Invalid Token"
  }
  ```
  ```
  curl --location 'http://localhost:5556/users/me' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 3008,
    "message": "Failed to retrieve user profile"
  }
  ```

