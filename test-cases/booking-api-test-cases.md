# Test Cases — Restful-Booker API

Base URL: `https://restful-booker.herokuapp.com` · Tools: Postman, pytest (automated in **qa-api-automation**)

| ID | Endpoint | Title | Request | Expected | Auto |
|---|---|---|---|---|---|
| API-01 | `GET /ping` | Health check | — | `201` | ✅ |
| API-02 | `POST /auth` | Token for valid credentials | admin / password123 | `200`, body has non-empty `token` | ✅ |
| API-03 | `POST /auth` | Invalid credentials | wrong password / unknown user / empty | `401`, no token → **actual 200, BUG-API-01** | ✅ |
| API-04 | `POST /booking` | Create booking | valid body | `200`, `bookingid` (int), `booking` equals request body | ✅ |
| API-05 | `POST /booking` | Response contract | valid body | body matches JSON Schema (types, required fields, date format) | ✅ |
| API-06 | `GET /booking/{id}` | Get booking | existing id | `200`, data equals created booking | ✅ |
| API-07 | `GET /booking` | List contains new booking | — | `200`, array of `{bookingid}` includes new id | ✅ |
| API-08 | `GET /booking?firstname=&lastname=` | Filter by name | names of created booking | only that id returned | ✅ |
| API-09 | `GET /booking?firstname=` | Filter by unknown name | random string | `200`, `[]` | ✅ |
| API-10 | `PUT /booking/{id}` | Full update | token cookie + new body | `200`, all fields replaced | ✅ |
| API-11 | `PATCH /booking/{id}` | Partial update | token + one field | `200`, only that field changed | ✅ |
| API-12 | `PUT /booking/{id}` | Update without token / with invalid token | no cookie / `token=invalid` | `403`, data unchanged | ✅ |
| API-13 | `DELETE /booking/{id}` | Delete booking | token | `201` (quirk), then `GET` → `404` | ✅ |
| API-14 | `DELETE /booking/{id}` | Delete without token | no cookie | `403`, booking still exists | ✅ |
| API-15 | `GET /booking/{id}` | Non-existing id | 0, -1, 999999999, `abc` | `404` | ✅ |
| API-16 | `POST /booking` | Missing required field | body without firstname / lastname / totalprice / bookingdates | `400` → **actual 500, BUG-API-02** | ✅ |
| API-17 | `POST /booking` | Empty body | `{}` | `4xx` | ✅ |
