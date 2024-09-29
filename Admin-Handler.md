# Admin Endpoints
 
## 1. **Get All Profiles**
 
### Endpoint
`GET /profiles`
 
### Description
Returns a list of all available users. If a username is provided in the query parameters, it returns details of that specific user.
 
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/admin/profiles`](http://localhost:5556/admin/profiles)
- **Query Parameters**:
  - **username** (optional): username to fetch a particular user.
    - Example: `anish`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/admin/profiles?username=anish' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc2OTg1NTF9.Asg-m8hJmjKS5wODvrZYtsSHg50RBuugZ1vfkwrr9k8'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "User profiles fetched successfully",
    "data": [
        {
            "userId": 1,
            "username": "admin",
            "password": "",
            "email": "admin@gmail.com",
            "mobile": 9898989898,
            "notificationPreference": "",
            "isAdmin": true,
            "Role": "admin"
        }
     ]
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
  curl --location 'http://localhost:5556/admin/profiles' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 3002,
    "message": "Failed to fetch user profiles"
  }
  ```

## 2. **Delete User**
 
### Endpoint
`DELETE /delete/{username}`
 
### Description
Deletes a user present.
 
### Request
- **Method**: DELETE
- **URL**: `[http://localhost:5556/admin/delete/{username}`](http://localhost:5556/admin/delete/{username})
- **Path Variables**:
  - **username** : username to delete a particular user.
    - Example: `anish`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request DELETE 'http://localhost:5556/admin/delete/anish'\header'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3NjkwOTAzfQ.hZrUfO-j0X6BfYk33LXmALZLWJhYuJAFgQH5cTluwDg'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status":"success",
    "message": "User deleted successfully"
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
  curl --location 'http://localhost:5556/admin/delete/anish' \--header 'Authorization: Bearer yvtyv'
- **500**: Internal Server Error
  ```json
  {
    "code": 3002,
    "message": "Failed to fetch user profiles"
  }
  ```

## 3. **Delegate User**
 
### Endpoint
`PATCH /delegate/{username}`
 
### Description
Delegates the status of a user to admin.
 
### Request
- **Method**: PATCH
- **URL**: `[http://localhost:5556/admin/delegate/{username}`](http://localhost:5556/admin/delegate/{username})
- **Path Variables**:
  - **username** : username to delegate a particular user.
    - Example: `anish`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request PATCH 'http://localhost:5556/admin/delegate/rishabh' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3NzAzNDg5fQ.hAhIlYf5-7qA233t2rUecEHr4bwnzJKldvWrn8BfF00'

```
 
### Responses
- **200**: Success
  ```json
  {
    "status":"success",
    "message": "User deleted successfully"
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
  curl --location 'http://localhost:5556/admin/delegate/anish' \--header 'Authorization: Bearer yvtyv'
- **500**: Internal Server Error
  ```json
  {
    "code": 3004,
    "message": "Failed to delegate user"
  }
  ```
  ```
  curl --location --request PATCH 'http://localhost:5556/admin/delegate/rishabh' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3Njk5ODQxfQ.5Hk8sg7mutR7hQEMj9RcKW1A-lAReLRJPEBOIrObDJQ'

  ```

## 4. **Unavailable Crypto Requests**
 
### Endpoint
`GET /requests/`
 
### Description
Search for unavailable crypto requests from users
 
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/admin/requests/{username}`](http://localhost:5556/admin/requests/{username})
- **Path Variables**:
  - **username** : username for requests of a particular user.
    - Example: `anish`
- **Query Parameters**:
  - **crypto** (optional): cryptocurrency name to search for in the requests.
    - Example: `abcdef`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/admin/requests' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3NzAzNDg5fQ.hAhIlYf5-7qA233t2rUecEHr4bwnzJKldvWrn8BfF00'

```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Requests fetched successfully",
    "data": {
        "count": 3,
        "data": [
            {
                "count": 2,
                "crypto_symbol": "dfshjf",
                "requests": [
                    {
                        "crypto_symbol": "dfshjf",
                        "user_name": "pravin",
                        "request_message": "Please add this cryptocurrency.",
                        "status": "Pending",
                        "timestamp": "2024-09-20T09:55:55.418204+05:30"
                    },
                    {
                        "crypto_symbol": "dfshjf",
                        "user_name": "rishabh",
                        "request_message": "Please add this cryptocurrency.",
                        "status": "Pending",
                        "timestamp": "2024-09-20T14:04:30.867831+05:30"
                    }
                ]
            },
            {
                "count": 1,
                "crypto_symbol": "dfshjfhv",
                "requests": [
                    {
                        "crypto_symbol": "dfshjfhv",
                        "user_name": "rishabh",
                        "request_message": "Please add this cryptocurrency.",
                        "status": "Pending",
                        "timestamp": "2024-09-20T16:11:23.259964+05:30"
                    }
                ]
            }
        ]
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
  curl --location 'http://localhost:5556/admin/requests' \--header 'Authorization: Bearer yvtyv'
- **500**: Internal Server Error
  ```json
  {
    "code": 3005,
    "message": "Failed to fetch requests"
  }
  ```
  ```
  curl --location --request PATCH 'http://localhost:5556/admin/delegate/rishabh' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3Njk5ODQxfQ.5Hk8sg7mutR7hQEMj9RcKW1A-lAReLRJPEBOIrObDJQ'

  ```

## 5. **Act on Unavailable Crypto Requests**
 
### Endpoint
`PUT /requests/`
 
### Description
Search for unavailable crypto requests from users
 
### Request
- **Method**: PUT
- **URL**: `[http://localhost:5556/admin/requests/{crypto}`](http://localhost:5556/admin/requests/{username})
- **Path variables**:
  - **crypto** (optional): cryptocurrency name to search for in the requests.
    - Example: `abcdef`
- **Query Parameters**:
  - **status** : status whether to accept or reject the request
    - Example: `accepted`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request PUT 'http://localhost:5556/admin/requests/WXtdIo?status=Rejected' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3NzAzNDg5fQ.hAhIlYf5-7qA233t2rUecEHr4bwnzJKldvWrn8BfF00' \
--data ''

```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Acted on Requests successfully"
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
  curl --location 'http://localhost:5556/admin/requests/WXtdIo?status=Rejected' \--header 'Authorization: Bearer yvtyv'
- **500**: Internal Server Error
  ```json
  {
    "code": 3006,
    "message": "Failed to update requests"
  }
  ```
  ```
  curl --location --request PATCH 'http://localhost:5556/admin/requests/WXtdIo?status=Rejected' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzI3Njk5ODQxfQ.5Hk8sg7mutR7hQEMj9RcKW1A-lAReLRJPEBOIrObDJQ'

  ```