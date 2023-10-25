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
GET /api/v1/reserve/spaces HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of Space objects within a data envelope.

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "652038af1b2271aa002c0a0b",
      "name": {
        "zh-tw": "學生活動中心",
        "en": "Student Activity Center"
      }
    }, 
    {
      "id": "652038af1b2271aa002c0a0c",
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
GET /api/v1/reserve/items HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of Item objects within a data envelope.

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "652038af1b2271aa002c0a09",
      "name": {
        "zh-tw": "塑膠椅",
        "en": "Plastic Chairs"
      }, 
      quantity: 30
    }, 
    {
      "id": "652038af1b2271aa002c0a0a",
      "name": {
        "zh-tw": "長桌",
        "en": "Tables"
      }, 
      quantity: 2
    }
  ]
}
```

Where an Item object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| id          | string | A unique identifier for the item.               |
| name        | string | The item’s names.                               |
| quantity    | integer| The item’s quantity.                            |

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
POST /api/v1/reserve/reservation HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8

{
  "submit_time": "2023-10-08T20:19:53.567+08:00",
  "organization": "individual", 
  "contact": "王曉鳴",
  "department_grade": "資科二",
  "email": "utsa@go.utaipei.edu.tw",
  "reason": "迎新活動",
  "space_reservations": [
    {
      "space_id": "652038af1b2271aa002c0a0b",
      "start_date": "2023-10-17",
      "start_time": "08:00",
      "duration": "04:00"
    }
  ],
  "item_reservations": [
    {
      "item_id": "652038af1b2271aa002c0a09",
      "start_date": "2023-10-11",
      "end_date": "2023-10-18",
      "quantity": 10
    }
  ],
  "note": ""
}
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `submit_time`   | string   | required   | 表單提交時間，規則範例`2023-10-08T20:19:53.567+08:00` |
| `organization`  | string   | required   | 借用單位（社團／系所／行政單位等）                 |
| `contact`       | string   | required   | 聯絡人                                          |
| `department_grade`| string | required   | 聯絡人系級                                       |
| `email`         | string   | required   | 電子信箱                                         |
| `reason`        | string   | required   | 借用原因／用途                                   |
| `space_reservations` | Array | required | 場地預約資料，Space_Reservation物件清單           |
| `item_reservations` | Array | required  | 物品預約資料，Item_Reservation物件清單            |
| `note`          | string   |            | 備註                                            |

Space_Reservation object: 

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `space_id`      | string   | required   | 場地ID                                          |
| `start_date`    | string   | required   | 開始借用日期，規則範例`2023-10-08`                |
| `start_time`    | string   | required   | 開始借用時間，規則範例`13:00`                     |
| `duration`      | string   | required   | 借用時長（單位為小時），規則範例`04:00`            |

Item_Reservation object: 

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `item_id`       | string   | required   | 器材ID                                          |
| `start_date`    | string   | required   | 開始借用日期，規則範例`2023-10-11`                |
| `end_date`      | string   | required   | 結束借用時間，規則範例`2023-10-18`                |
| `quantity`      | integer  | required   | 借用數量                                         |

Example response:

```
HTTP/1.1 200 OK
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
GET /api/v1/reserve/reservation/{id} HTTP/1.1
Host: utsa.utaipei.edu.tw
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
GET https://utsa.utaipei.edu.tw/api/v1/reserve/spaceAvailability/{space_id}?date={yyyy-mm-dd}&time={hh:mm}&duration={hh:mm}
```

Example request:

```
GET /api/v1/reserve/spaceAvailability/{space_id} HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is a SpaceAvailability object within a data envelope.

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "start_date": "2023-10-09",
    "start_time": "08:00",
    "duration": "04:00", 
    "availability": 1
  }
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_date  | string | An ISO-format date string.                      |
| start_time  | string | An ISO-format time string.                      |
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
GET /api/v1/reserve/spaceAvailabilities/{space_id} HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of SpaceAvailability objects within a data envelope.

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "start_date": "2023-10-09",
      "start_time": "08:00",
      "duration": "04:00", 
      "availability": 1
    },
    {
      "start_date": "2023-10-09",
      "start_time": "13:00",
      "duration": "04:00", 
      "availability": 1
    }
  ]
}
```

Where a SpaceAvailability object is:

| Field       | Type   | Description                                     |
| ------------|--------|-------------------------------------------------|
| start_date  | string | An ISO-format date string.                      |
| start_time  | string | An ISO-format time string.                      |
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
GET /api/v1/reserve/itemAvailability/{item_id} HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an ItemAvailability object within a data envelope.

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "start_date": "2023-10-11",
    "end_date": "2023-10-13", 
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
GET /api/v1/reserve/itemAvailabilities/{item_id} HTTP/1.1
Host: utsa.utaipei.edu.tw
Content-Type: application/json
Accept: application/json
Accept-Charset: utf-8
```

The response is an array of ItemAvailability objects within a data envelope.

Example response:

```
HTTP/1.1 200 OK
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
      "end_date": "2023-10-25",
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
