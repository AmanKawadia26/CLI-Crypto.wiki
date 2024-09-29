# Crypto Endpoints
 
## 1. **Get Top Cryptocurrencies**
 
### Endpoint
`GET /cryptos`
 
### Description
Returns a list of all available top cryptocurrencies. If a count is provided in the query parameters, it returns details of that amount of specific top cryptocurrencies.
 
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/cryptos`](http://localhost:5556/cryptos)
- **Query Parameters**:
  - **count** (optional): count to fetch details of particular count cryptocurrencies.
    - Example: `5`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/cryptos?count=1' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc3MDgzMDl9.AotIBwFXNTC-OvPYYudcYvshFPw9MhSmS5AYaqG-lss'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Top cryptocurrencies retrieved successfully",
    "data": [
        {
            "cmc_rank": 1,
            "date_added": "2010-07-13T00:00:00.000Z",
            "id": 1,
            "last_updated": "2024-09-29T15:03:00.000Z",
            "name": "Bitcoin",
            "quote": {
                "USD": {
                    "fully_diluted_market_cap": 1379690520905.52,
                    "percent_change_1h": -0.15326565,
                    "percent_change_24h": -0.0093006,
                    "percent_change_30d": 12.97282134,
                    "percent_change_60d": -0.99991788,
                    "percent_change_7d": 4.78244436,
                    "percent_change_90d": 4.64860319,
                    "price": 65699.55
                }
            },
            "slug": "bitcoin",
            "symbol": "BTC"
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
  curl --location 'http://localhost:5556/cryptos/count=1' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 5002,
    "message": "Invalid request payload"
  }
  ```

## 2. **Get Top Cryptocurrencies**
 
### Endpoint
`GET /cryptos/{cryptoname}`
 
### Description
Returns details of specified cryptocurrency.
### Request
- **Method**: GET
- **URL**: `[http://localhost:5556/cryptos/{cryptoname}`](http://localhost:5556/cryptos/{cryptoname})
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location 'http://localhost:5556/cryptos/BTC' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc1OTYwMjV9.O9AqeNNJ7awHOwKc8UOEPWqvq013EcbAvi5YA471DR8'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Cryptocurrency details retrieved successfully",
    "data": {
        "cmc_rank": 1,
        "date_added": "2010-07-13T00:00:00.000Z",
        "id": 1,
        "last_updated": "2024-09-29T04:23:00.000Z",
        "name": "Bitcoin",
        "quote": {
            "USD": {
                "fully_diluted_market_cap": 1379973691037.39,
                "percent_change_1h": -0.12833497,
                "percent_change_24h": -0.53817005,
                "percent_change_30d": 11.13722584,
                "percent_change_60d": -0.25097632,
                "percent_change_7d": 4.12809308,
                "percent_change_90d": 3.76654824,
                "price": 65713.03
            }
        },
        "slug": "bitcoin",
        "symbol": "BTC"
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
  curl --location 'http://localhost:5556/cryptos/BTC' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 5002,
    "message": "Invalid request payload"
  }
  ```

## 3. **Set price Alert**
 
### Endpoint
`POST /cryptos/alert`
 
### Description
Sets a price alert for the cryptocurrency specified
### Request
- **Method**: POST
- **URL**: `[http://localhost:5556/cryptos/alert`](http://localhost:5556/cryptos/alert)
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: 
```json
   {
    "crypto_symbol" : "BTC",
    "target_price" : 75000
   }
```
```
curl --location 'http://localhost:5556/cryptos/alert' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc3MDgzMDl9.AotIBwFXNTC-OvPYYudcYvshFPw9MhSmS5AYaqG-lss' \
--data '{
    "crypto_symbol" : "BTC",
    "target_price" : 75000
}'
```
 
### Responses
- **200**: Success
  ```json
  {
    "status": "success",
    "message": "Price alert set successfully",
    "data": {
        "current_price": 65739.2612103118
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
  curl --location 'http://localhost:5556/cryptos/alert' \--header 'Authorization: Bearer yvtyv'
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 6001,
    "message": "Current price is higher than the target price"
  }
  ```
  ```
  curl --location 'http://localhost:5556/cryptos/alert' \--header 'Content-Type: application/json' \--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFuaXNoIiwicm9sZSI6InVzZXIiLCJleHAiOjE3Mjc3MDgzMDl9.AotIBwFXNTC-OvPYYudcYvshFPw9MhSmS5AYaqG-lss' \--data '{
    "crypto_symbol" : "BTC",
    "target_price" : 65000}'
  ```

