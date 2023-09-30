# Route Structure
```
/API
├── /......
├── /Reserve
│   ├── /CheckSpaceAvailability/{Space}
│   ├── /CheckItemAvailableQuantity/{Item}
│   ├── /
└── /......
```
# API Description
## GET `/API/Reserve/CheckSpaceAvailability/{Space}`
確認場地是否可預約  
Check whether the specific space is available  
### Parameters
- Space: required, string, 欲查詢場地.
  - StudentActivityCenter: 學生活動中心
  - CinPuBuildingB1Stage: 勤樸樓B1小舞台
- StartDateTime: string, 時段開始日期時間  
  ISO 8601 format: `YYYY-MM-DDThh:mm:ss+hh:mm`. For example: `2023-10-02T08:00:00+08:00`
- Duration: string, 時段持續時間  
  `hh:mm`. For example: `04:00`
### Response
application/json  
- Availability: boolean, true/false

## GET `/API/Reserve/CheckItemAvailableQuantity/{Item}`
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



---
← [Routes](https://github.com/utaipei-sa/reserve.utsa/wiki/Routes)  
→ [Database Structure](https://github.com/utaipei-sa/reserve.utsa/wiki/Database-Structure)  
