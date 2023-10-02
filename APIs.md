#### Contents
- [Overview](#1-Overview)
- [Authorization](#2-Authorization)
- [Resources](#3-Resources)
  - [Reservations](#31-Reservations)
- [Testing](#4-Testing)

## 1. Overview
## 2. Authorization

## 3. Resources

### 3.1. Reservations

#### Getting the space list
Returns the list of the spaces.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/spaces
```

Example request:

```
GET /api/v1/reserve/spaces HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of Space objects within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "5303d74c64f66366f00cb9b2a94f3251bf5",
      "name": {
        "zh-tw": "學生活動中心",
        "en": "Student Activity Center"
      }
    }, 
    {
      "id": "5303d74c64f66366f00cb9b2a94f3251ac8",
      "name": {
        "zh-tw": "勤樸樓B1小舞台",
        "en": "Cin-Pu Building B1 Stage"
      }
    }
  ]
}
```

Where a Space object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| id          | string | A unique identifier for the publication.        |
| name        | string | The space’s names.                              |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 401 Unauthorized     | The `accessToken` is invalid, lacks the `listPublications` scope or has been revoked. |
| 403 Forbidden        | The request attempts to list publications for another user.                           |

#### Getting the item list
Returns the list of the items.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/items
```

......

#### Creating a reservation
Create a space or item reservation.

```
POST https://utsa.utaipei.edu.tw/api/v1/reserve/reservation
```

Example request:

```
POST /api/v1/reserve/reservation HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8

{
  "submitTime": "2023-10-02T12:51:32",
  "organization": "individual", 
  "contact": "王曉鳴",
  "email": "utsa@go.utaipei.edu.tw",
  "spaceReservations": [
    {
      "spaceId": "5303d74c64f66366f00cb9b2a94f3251bf5",
      "startTime": 2023-10-09T08:00,
      "duration": 04:00
    }
  ],
  "itemReservations": [],
  "note": ""
}
```

......

#### Getting a reservation
Get a specific reservation by ID.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/reservation/{id}
```

......

#### Updating a reservation
Update a specific reservation by ID.

```
Put https://utsa.utaipei.edu.tw/api/v1/reserve/reservation/{id}
```

......

#### Deleting a reservation.
Delete a specific reservation by ID.

```
Delete https://utsa.utaipei.edu.tw/api/v1/reserve/reservation/{id}
```

......

#### Getting space availability
Get the data of whether a space is available in a specific time slot.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/spaceAvailability/{space_id}
```

......

#### Getting space availabilities
Get the data of whether a space is available in multiple time slots.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/spaceAvailabilities/{space_id}
```

......

#### Getting item availability
Get the data of how many items are available in a specific time slot.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/itemAvailability/{item_id}
```

......

#### Getting item availabilities
Get the data of how many items are available in multiple time slots.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/itemsAvailabilities/{item_id}
```

......

---

How to write the API documentation:
- [How to Write API Documentation: Best Practices and Examples](https://www.altexsoft.com/blog/api-documentation/)
- [Salesforce Healthcare API](https://developer.salesforce.com/docs/industries/health/references/clinical_diagnostics?meta=Get%2Bobservations)
- [Medium/medium-api-docs](https://github.com/Medium/medium-api-docs)

---
← [Routes](https://github.com/utaipei-sa/reserve.utsa/wiki/Routes)  
→ [Database Structure](https://github.com/utaipei-sa/reserve.utsa/wiki/Database-Structure)  
