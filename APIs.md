Still editing. DO NOT FOLLOW THIS DIRECTION!
How to write the API documentation:
- [How to Write API Documentation: Best Practices and Examples](https://www.altexsoft.com/blog/api-documentation/)
- [Salesforce Healthcare API](https://developer.salesforce.com/docs/industries/health/references/clinical_diagnostics?meta=Get%2Bobservations)
- [Medium/medium-api-docs](https://github.com/Medium/medium-api-docs)

## 1. Overview
## 2. Authorization

## 3. Resources

### 3.1. Reservations

#### Getting the space list
Returns the list of the spaces.

```
GET https://utsa.utaipei.edu.tw/api/v1/spaces
```

Example request:

```
GET /v1/space HTTP/x.x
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
  "data": [{
    "id": 5303d74c64f66366f00cb9b2a94f3251bf5",
    "name": {
      "zh-tw": "學生活動中心",
      "en": "Student Activity Center"
    }
  }, 
  {
    "id": 5303d74c64f66366f00cb9b2a94f3251ac8",
    "name": {
      "zh-tw": "勤樸樓B1小舞台",
      "en": "Cin-Pu Building B1 Stage"
    }
  }]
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


---
## Call the API
Base URL: `<Domain name>/api/<API version>/<Resource type>`  
For example: `utsa.utaipei.edu.tw/api/v1/CheckSpaceAvailability`

# Reservation
## Summary
### Get Space Availability
[GET] `/SpaceAvailability`  
_Mixes in conditionSearchParams._  
Retrieves a set of records by using filters.  
#### Request
_(examples here)_  
#### Query parameters
`space` | string  
Specifies the ID(name) of the space with the condition.  
#### Responses
##### 200
Request is successful.  
_(Example here)_  
###### Body
Media type: application/json   
---  
`startTime` | string  
_texttexttext_  
`availability` |   


......
---

# Route Structure
```
/api
├── /......
├── /reserve
│   ├── [GET] /checkSpaceAvailability/{space}
│   ├── [GET] /checkItemAvailableQuantity/{item}
│   ├── [POST]/newReservation
│   ├── /
└── /......
```

# API Description
## GET `/api/reserve/checkSpaceAvailability/{space}`
確認場地是否可預約  
Check whether the specific space is available  
### Parameters
- Space: required, string, 欲查詢場地.
  - StudentActivityCenter: 學生活動中心
  - CinPuBuildingB1Stage: 勤樸樓B1小舞台
- TimeSlots： required, Array, 查詢時段
  - StartDateTime: string, 時段開始日期時間  
    ISO 8601 format: `YYYY-MM-DDThh:mm:ss+hh:mm`. For example: `2023-10-02T08:00:00+08:00`
  - Duration: string, 時段持續時間  
    `hh:mm`. For example: `04:00`
### Response
application/json  
- Availability: boolean, true/false

## GET `/api/reserve/checkItemAvailableQuantity/{item}`
Check how many items are available  
### Parameters
- Item: required, string, 欲查詢物品.
- StartDateTime: string, 時段開始日期時間  
  ISO 8601 format: `YYYY-MM-DDThh:mm:ss+hh:mm`. For example: `2023-10-02T08:00:00+08:00`
- Duration: string, 時段持續時間  
  `hh:mm`. For example: `04:00`
- Quantity: integer, 數量
### Response
application/json
- Availability: boolean, true/false
- TotalQuantity: integer, 該物品總數量
- AvailableQuantity: integer, 該物品可用數量

## POST `/api/reserve/newReservation`
Submit a reservation form response
### Parameters
- SubmitTime: string, 表單送出時間
- Organization: required, string, 借用單位
  - Individual: 個人
- Contact: required, string, 聯絡人姓名
- DepartmentAndGrade: string, 聯絡人系級
- Email: required, string, 電子信箱
- SpaceReservation: required, Array
- ItemBorrowing: required, Array
- Note: string, 備註
### Response


---
← [Routes](https://github.com/utaipei-sa/reserve.utsa/wiki/Routes)  
→ [Database Structure](https://github.com/utaipei-sa/reserve.utsa/wiki/Database-Structure)  
