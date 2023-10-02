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
      "id": "9821b87e24b83626f00cb9b2a94d8264c97",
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
| id          | string | A unique identifier for the space.              |
| name        | string | The space’s names.                              |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

#### Getting the item list
Returns the list of the items.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/items
```

Example request:

```
GET /api/v1/reserve/items HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of Item objects within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "2936d09a85f66366f00cb9b2a94f8375ce2",
      "name": {
        "zh-tw": "塑膠椅",
        "en": "Plastic Chairs"
      }
    }, 
    {
      "id": "8274e98c24f66366f00cb9b2a94f0836a83",
      "name": {
        "zh-tw": "長桌",
        "en": "Tables"
      }
    }
  ]
}
```

Where an Item object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| id          | string | A unique identifier for the item.               |
| name        | string | The item’s names.                               |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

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
  "submit_time": "2023-10-02T12:51:32",
  "organization": "individual", 
  "contact": "王曉鳴",
  "email": "utsa@go.utaipei.edu.tw",
  "space_reservations": [
    {
      "space_id": "5303d74c64f66366f00cb9b2a94f3251bf5",
      "start_time": 2023-10-09T08:00,
      "duration": 04:00
    }
  ],
  "item_reservations": [],
  "note": ""
}
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `submit_time`   | string   | required   | 表單提交時間                                     |
| `organization`  | string   | required   | 借用單位（社團／系所／行政單位等）                 |
| `contact`       | string   | required   | 聯絡人                                          |
| `email`         | string   | required   | 電子信箱                                         |
| `space_reservations` | Array | required | 場地預約資料                                     |
| `item_reservations` | Array | required  | 物品預約資料                                     |
| `note`          | string   |            | 備註                                            |

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{......}
```

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The reservation time slot is unavailable.                                             |

#### Getting a reservation
Get a specific reservation by ID.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/reservation/{id}
```

Example request:

```
GET /api/v1/reserve/reservation/{id} HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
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

Example request:

```
GET /api/v1/reserve/spaceAvailability/{space_id} HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is a SpaceAvailability object within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "start_time": "2023-10-09T08:00",
    "duration": "04:00", 
    "availability": 1
  }
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_time  | string | An ISO-format date&time string.                 |
| duration    | string | An ISO-format time string.                      |
| availability| integer| 1:available. 0:unavailable. 2:cooling down.     |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

#### Getting space availabilities
Get the data of whether a space is available in multiple time slots.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/spaceAvailabilities/{space_id}
```

Example request:

```
GET /api/v1/reserve/spaceAvailabilities/{space_id} HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of SpaceAvailability objects within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "start_time": "2023-10-09T08:00",
      "duration": "04:00", 
      "availability": 1
    },
    {
      "start_time": "2023-10-09T13:00",
      "duration": "04:00", 
      "availability": 1
    }
  ]
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_time  | string | An ISO-format date&time string.                 |
| duration    | string | An ISO-format time string.                      |
| availability| integer| 1:available. 0:unavailable. 2:cooling down.     |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

#### Getting item availability
Get the data of how many items are available in a specific time slot.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/itemAvailability/{item_id}
```

Example request:

```
GET /api/v1/reserve/itemAvailability/{item_id} HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an ItemAvailability object within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "start_time": "2023-10-09T08:00",
    "duration": "04:00", 
    "available_quantity": 15
  }
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_date  | string | 借用日期（YYYY-MM-DD）                           |
| end_date    | string | 歸還日期（YYYY-MM-DD）                           |
| available_quantity| integer| The quantity of available items.          |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

#### Getting item availabilities
Get the data of how many items are available in multiple time slots.

```
GET https://utsa.utaipei.edu.tw/api/v1/reserve/itemsAvailabilities/{item_id}
```

Example request:

```
GET /api/v1/reserve/itemAvailabilities/{item_id} HTTP/x.x
Host: utsa.utaipei.edu.tw
Authorization: x
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of ItemAvailability objects within a data envelope.

Example response:

```
HTTP/x.x 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "start_date": "2023-10-11",
      "end_date": "2023-10-13",
      "available_quantity": 15
    },
    {
      "start_date": "2023-10-18",
      "end_date": "2023-10-10",
      "available_quantity": 20
    }
  ]
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_date  | string | 借用日期（YYYY-MM-DD）                           |
| end_date    | string | 歸還日期（YYYY-MM-DD）                           |
| available_quantity| integer| The quantity of available items.          |

Possible errors:

| Error code           | Description                                                                           |
| ---------------------|---------------------------------------------------------------------------------------|
| 400 Bad Request      | The request is bad.                                                                   |

---

How to write the API documentation:
- [How to Write API Documentation: Best Practices and Examples](https://www.altexsoft.com/blog/api-documentation/)
- [Salesforce Healthcare API](https://developer.salesforce.com/docs/industries/health/references/clinical_diagnostics?meta=Get%2Bobservations)
- [Medium/medium-api-docs](https://github.com/Medium/medium-api-docs)

---
← [Routes](https://github.com/utaipei-sa/reserve.utsa/wiki/Routes)  
→ [Database Structure](https://github.com/utaipei-sa/reserve.utsa/wiki/Database-Structure)  
