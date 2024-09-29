# Auth API Endpoints
 
## 1. **Signup**
 
### Endpoint
`POST /signup`
 
### Description
Allows users to sign up by providing their username, email, password, phone number.
 
### Request
- **Method**: POST
- **URL**: `[http://localhost:5556/api/games`](http://localhost:5556/signup)
- **Body**: (JSON)
```json
  {
    "username": "anish",
    "password": "Anish@123"
    "email": "anish123@gmail.com"
    "mobile": 8306170476
  }
  ```
```
curl --location 'http://localhost:5556/signup' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username" : "anish",
    "password" : "Anish@123",
    "email" : "anish123@gmail.com",
    "mobile" : 8306170476
}'
```
 
### Responses
- **200**: Success 
  ```json
  {
    "code": 200,
    "message": "Signup successful"
  }
  ```
- **400**: Bad request
  ```json
  {
    "code": 1xxx,
    "message": "Invalid request"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 1005,
    "message": "Signup Failed"
  }
  ```
 
## 2. **Login**
 
### Endpoint
`POST /login`
 
### Description
Allows users to log in by providing their email and password.
 
### Request
- **Method**: POST
- **URL**: `[http://localhost:5556/login`](http://localhost:5556/login)
- **Request Body**:
  ```json
  {
    "username": "anish",
    "password": "Anish@123"
  }
  ```
 
```
curl --location 'http://localhost:5556/signup' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username" : "anish",
    "password" : "Anish@123",
    "email" : "anish123@gmail.com",
    "mobile" : 8306170476
}'
```
 
### Responses
- **200**: Game Created
  ```json
  {
    "status": "success",
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc2OTUyMjZ9.K58UTiTcLVIBLE1f6rVC88pMdfSeNDA8mz_yARjujVg"
  }
  ```
- **400**: Bad Request (Validation error)
  ```json
  {
    "code": 5001,
    "message": "Invalid request body"
  }

- **401**: Unauthorized
  ```json
  {
    "code": 1006,
    "message": "Unauthorized"
  }
 
## 3. **Logout**
 
### Endpoint
`POST /logout`
 
### Description
Updates details of an existing game. Admin access is required.
 
### Request
- **Method**: POST
- **URL**: `[http://localhost:5556/logout`](http://localhost:5556/logout)
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request POST 'http://localhost:5556/logout' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc2OTUyMjZ9.K58UTiTcLVIBLE1f6rVC88pMdfSeNDA8mz_yARjujVg'
```
 
### Responses
- **200**: Logout
  ```json
  {
    "status": "success",
    "message": "Logout successful"
  }
  ```
- **401**: Unauthorized
  Token is invalid

 
