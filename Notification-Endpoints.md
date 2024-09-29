# Notification Endpoints
 
## 1. **Get Notifications**
 
### Endpoint
`GET /notifications`
 
### Description
Returns notifications of the user.
 
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/notifications`](http://localhost:5556/notifications)
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/notifications' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc3MDgzMDl9.AotIBwFXNTC-OvPYYudcYvshFPw9MhSmS5AYaqG-lss'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Notifications retrieved",
    "data": {
      [
        {
           "index": 1,
           "message": "Your price alert for BTC (ID: 1) at target price 65000 has been fulfilled at current price 65233.98."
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
  curl --location 'http://localhost:5556/notifications' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 3007,
    "message": "Failed to check notifications"
  }
  ```

