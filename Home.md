# CryptoTracker Wiki

## Overview

CryptoTracker is a Go-based command-line application that allows users to track cryptocurrency prices, set price alerts, and manage user profiles. It offers two types of roles: **Admin** and **User**. Both roles have access to specific features within the app, providing a tailored experience for each type of user.

Users can:
- View cryptocurrency data in graphical formats.
- Set alerts for price fluctuations.
- Request the addition of unsupported cryptocurrencies.

Admins have additional control over user management, including:
- Adding and deleting users.
- Escalating roles.
- Approving or rejecting user requests for unavailable cryptocurrencies.

---

## Features

### For Users:
- **View Cryptocurrencies:** Users can view the top 10 cryptocurrencies and their data.
- **Set Price Alerts:** Allows users to set custom price alerts for their chosen cryptocurrencies.
- **Graphical Representation:** Users can view 30-day graphs of cryptocurrency price trends.
- **Request Unavailable Cryptos:** Users can request tracking for cryptocurrencies that are not yet supported.
- **Notification Center:** Notifications are shown to users when they log in, indicating the status of requests or alert updates.

### For Admins:
- **Manage Users:** Admins can add, delete, and view user profiles.
- **Delegate Roles:** Admins have the ability to escalate user roles.
- **Review Unavailable Crypto Requests:** Admins can approve or reject requests for unavailable cryptocurrencies.

---

## Endpoints

These are the endpoints used in CryptoTracker. Each endpoint corresponds to a specific functionality, either for user or admin roles. Full documentation and implementation details for each endpoint are available [here](https://app.swaggerhub.com/apis/AKAWADIA25/crypto-tracker_api/1.0.0).

| Method | Endpoint                                 | Description                                                          |
|--------|------------------------------------------|----------------------------------------------------------------------|
| POST   | [`/login`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Auth-Endpoints#2-login)                                 | User login                                                           |
| POST   | [`/signup`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Auth-Endpoints#1-signup)                                | User signup                                                          |
| POST   | [`/logout`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Auth-Endpoints#3-logout)                                | User logout                                                          |
| GET    | [`/users/me`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/User-Endpoints#1-get-user-profile)                              | View user profile                                                    |
| GET    | [`/notifications`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Notification-Endpoints#1-get-notifications)                         | Check notifications                                                  |
| GET    | [`/cryptos`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Crypto-Handler#1-get-top-cryptocurrencies)                               | View top 10 cryptocurrencies                                         |
| GET    | [`/cryptos/{cryptoname}`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Crypto-Handler#2-get-top-cryptocurrencies)                  | Search cryptocurrency by name                                        |
| POST   | [`/cryptos/alert`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Crypto-Handler#3-set-price-alert)                         | Set a price alert for a cryptocurrency                               |
| GET    | [`/admin/profiles`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#1-get-all-profiles)                        | View all user profiles (Admin only)                                  |
| DELETE | [`/admin/delete/{username}`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#2-delete-user)               | Delete a user (Admin only)                                           |
| PATCH  | [`/admin/delegate/{username}`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#3-delegate-user)             | Escalate a user's role (Admin only)                                  |
| GET    | [`/admin/requests`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#4-unavailable-crypto-requests)                        | View all unavailable crypto requests (Admin only)                    |
| GET    | [`/admin/requests/{username}`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#4-unavailable-crypto-requests)             | View specific user’s unavailable crypto requests (Admin only)        |
| PUT    | [`/admin/requests/{crypto}`](https://github.com/AmanKawadia26/CLI-Crypto/wiki/Admin-Handler#5-act-on-unavailable-crypto-requests)               | Approve or reject a request for an unavailable crypto (Admin only)   |

---

## License 

This project is licensed under the MIT License - see the [LICENSE](https://github.com/AmanKawadia26/CLI-Crypto/wiki/LICENSE) file for details.

## Contact

Aman Kawadia - [akawadia25@gmail.com](mailto:akawadia25@gmail.com)
Project Link: https://github.com/AmanKawadia26/CryptoTracker