# 1. 簡介 Introduction

## 目錄 Table of Contents
- [1.1 目的 Purpose](#11-目的-purpose)
- [1.2 目標受眾 Intended Audience](#12-目標受眾-intended-audience)
- [1.3 目標使用 Intended Use](#13-目標使用-intended-use)
- [1.4 產品範圍 Product Scope](#14-產品範圍-product-scope)
- [1.5 定義與簡稱 Definition and Acronyms](#15-定義與簡稱-definition-and-acronyms)

---

## 1.1 目的 Purpose

提供一套場地與物品的預約系統，可讓使用者安排預約時間以避免衝突，且無需人為介入。  
To provide a spaces and items reservation system that can arrange reservation time to avoid conflicts without human 
interference.

## 1.2 目標受眾 Intended Audience

學生、社團、教師及職員。  
Students, clubs, teachers, and staffs.

## 1.3 目標使用 Intended Use

預約或借用某個特定時段的場地或物品。  
To reserve the space or borrow the items at a specific time.

## 1.4 產品範圍 Product Scope

臺北市立大學校內。  
In the school (University of Taipei).

## 1.5 定義與簡稱 Definition and Acronyms

- 場地 space: an empty area that is available to be used
- 物品 item: the organization's property that can be borrowed and the quantity may more than 1.
- 時段 time slot: a piece of time

---

下一節 Next →  
[2. 整體描述 Overall Description](./2_overall_description.md)

















# 2. 需求 Requirements

## 目錄 Table of Contents
- [2.1 使用者需求 User Needs](#21-使用者需求-user-needs)
  - [2.1.1 預約登記](#211-預約登記)
  - [2.1.2 預約登記取消或變更](#212-預約登記取消或變更)
  - [2.1.3 預約情況查詢](#213-預約情況查詢)
  - [2.1.4 帳戶建立與驗證](#214-帳戶建立與驗證)
  - [2.1.5 預約登記管理](#215-預約登記管理)
  - [2.1.6 系統設定](#216-系統設定)
- [2.2 假設與相依需求 Assumptions and Dependencies](#22-假設與相依套件-assumptions-and-dependencies)
  - []()

---

## 2.1 功能性需求 Functional Needs
使用者分為借用者與管理者，使用者可登記預約並管理自己登記的預約內容，管理者可管理所有場地及物品的預約資料。  

### 2.1.1 預約登記 Reservation
使用者借用時需填寫表單。  

場地借用表單（* 代表必填）：  
Space reservation form (* means required):
- 姓名*  
  Name*
- 申請單位*（預填「個人」）  
  d* (pre-fill "individual")
- 申請人系級  
  t
- 電子信箱*  
  Email*
- 借用原因/用途*  
  t*
- 場地借用資訊*（可加入多筆資料）
  - 場地別*
  - 預約時間範圍*（起始～結束，以時段為單位）
- 備註  
  Notes

物品借用表單（`*` 代表必填）：  
Item reservation form (`*` means required):
- 姓名*  
  Name*
- 申請單位*（預填「個人」）  
  d* (pre-fill "individual")
- 申請人系級  
  t
- 電子信箱*  
  Email*
- 借用原因/用途*  
  t*
- 物品借用資訊*（可加入多筆資料）  
  Item reservation information* ()
  - 物品種類*  
    Item category
  - 物品編號
    Item code
  - 借用數量*
    Reserve quantity
  - 借用時間範圍*（起始～結束，以時段為單位）
- 備註  
  Notes

場地可供預約的時段如下：  
Below are the time slots of which spaces are available for reservation:
- 08:00~12:00
- 13:00~17:00
- 18:00~22:00

物品可供預約的時段如下：  
Below are the time slots of which items are available for reservation:
- 12:01~12:00(d+1)

填寫表單後，寄送電子郵件進行通知或驗證：若需要驗證且尚未驗證，則寄送驗證信，驗證通過才算預約成功；若無需驗證或驗證完成，則直接完成預約。流程圖如下所示：

![Flow chart After submission of the reservation form](/docs/images/2.1.1.1.drawio.png)

### 2.1.2 預約登記取消或變更

### 2.1.3 預約情況查詢

### 2.1.4 帳戶建立與驗證

### 2.1.5 預約登記管理

### 2.1.6 系統設定


## 2.2 非功能需求 Non-Functional Requirements


---
← 上一節 Previous  
[1. 簡介 Introduction](./1_introduction.md)

下一節 Next →  
[3. 系統功能與需求 System Features and Requirements](./3_system_features_and_requirements.md)

















# 3. 系統規格 System Specifictions
## 目錄 Table of Contents
- [3.1 系統環境 System Environment](#31-系統環境-system-environment)
  - [3.1.1 前端 Frontend](#311-前端-frontend)
  - [3.1.2 後端 Backend](#312-後端-backend)
  - [3.1.3 資料庫 database](#313-資料庫-database)
- [3.2 使用者介面 User Interface](#32-使用者介面-user-interface)
- [3.3 前後端應用程式介面 APIs Between Frontend and Backend](#33-前後端應用程式介面-apis-between-frontend-and-backend)
  - [GET `/`](#get---指引訊息)
- [3.4 資料庫架構 Database Structure](#34-資料庫架構-database-structure)
---
## 3.1 系統環境 System Environment

### 3.1.1 前端 Frontend
Node.js  
Nuxt.js  

### 3.1.2 後端 Backend
Node.js  
Epress.js  

架構：


### 3.1.3 資料庫 Database
MongoDB

## 3.2 使用者介面 User Interface

## 3.3 前後端應用程式介面 APIs Between Frontend and Backend

### GET `/` : 指引訊息

### GET `/items` : 取得物品搜尋清單
- query parameters
  - item_id: 物品 _id  
    query, String, Optional  
    參考格式: /^[a-fA-F0-9]{24}$/  
    範例: 652765ed3d21844635674e71
  - name: 物品名稱  
    query, String, Optional
- response:
  - status: 200
    body: 
  - 
### GET `/spaces` : 取得場地搜尋清單
### POST `/reserve` : 新增預約資料
### GET `/reserve/:reservation_id` : 取得預約資料
- parameters:
  - reservation_id: 預約資料 _id
    path, String
    參考格式: /^[a-fA-F0-9]{24}$/  
    範例: 652765ed3d21844635674e71
- 

### PUT `/reserve/:reservation_id` : 更改預約資料
- parameters:
  - reservation_id: 預約資料 _id
    path, String
    參考格式: /^[a-fA-F0-9]{24}$/  
    範例: 652765ed3d21844635674e71
- 

### DELETE `/reserve/:reservation_id` : 刪除預約資料
- parameters:
  - reservation_id: 預約資料 _id
    path, String
    參考格式: /^[a-fA-F0-9]{24}$/  
    範例: 652765ed3d21844635674e71
- 

### GET `/item_available_time` : 查詢特定時段物品可預約數量
- parameters:
  - 
- 

### GET `/space_available_time` : 查詢特定時段場地是否可預約

## 3.4 資料庫架構 Database Structure

MongoDB

Database: utsa

Collections:

### items
- _id: ObjectId
- name: Object
  - zh-tw: String, 中文名稱
  - en: String, English name
- quantity: Int32, 開放預約數量
- item_codes: Array\<String\>, 物品編號/條碼
- exception_time: Array\<Object\>, 例外時段(不套用整體 quantity 規則)
  - start_time: Date, 開始時間
  - end_time: Date, 結束時間
  - quantity: Int32, 時段開放預約數量
### spaces
- _id: ObjectId
- name: Object
  - zh-tw: String, 中文名稱
  - en: String, English name
- open: Int32, 是否開放預約(整體規則), 1: 開放預約; 0: 不開放預約
- exception_time: Array\<Object\>, 例外時段(不套用整體 open 規則)
  - start_time: Date, 開始時間
  - end_time: Date, 結束時間
  - open: Int32, 時段是否開放預約, 1: 開放預約; 0: 不開放預約
### reservations
  - _id: ObjectId
  - status: Int32, wait_for_verify/new/update
  - history: Array\<Object\>
    - submit_timestamp: Date
    - server_timestamp: Timestamp
    - type: Int32, 同 status
  - user_id: ObjectId, 系統使用者 _id
  - organization: String, 預約單位(如某某社團)
  - name: String, 預約人姓名
  - department_grade: String, 預約人系級
  - email: String, 預約負責人聯絡用電子信箱
  - verify_code: String, 匿名使用者預約驗證碼
  - usage: String, 用途
  - notes: String, 備註
  - verified: Int32, 是否已預約, 1: 是; 0: 否
  - item_reservations: Array\<Object\>, 物品預約時段資料
    - item_id: ObjectId, 物品 _id
    - start_datetime: Date, 預約時段開始時間
    - end_datetime: Date, 預約時段結束時間
    - quantity: Int32, 時段借用數量
  - space_reservations: Array\<Object\>, 場地預約時段資料
    - space_id: ObjectId, 場地 _id
    - start_datetime: Date, 預約時段開始時間
    - end_datetime: Date, 預約時段結束時間
### item_reserved_time
- _id: ObjectId
- start_datetime: Date, 時段開始時間
- end_datetime: Date, 時段結束時間
- item_id: ObjectId, 物品 _id
- reserved_quantity: Int32, 時段被預約數量
- reservations: Array\<ObjectId\>, 預約紀錄 _id
### space_reserved_time
- _id: ObjectId
- start_datetime: Date, 時段開始時間
- end_datetime: Date, 時段結束時間
- space_id: ObjectId, Int32, 場地 _id
- reserved: 此時段是否被預約
- reservations: Array\<ObjectId\>, 預約紀錄 _id
### users
- _id: ObjectId
- name: String, 姓名
- email: String, 電子郵件
- email_verified: Int32, 電子郵件是否完成驗證, 1: True; 2: False
- organizations: Array\<String\>, 所加入的組織(社團、科系、行政部門等)
- reservations: Array\<ObjectId\>, 預約紀錄 _id
- passkeys: Array\<Object\>, 通行密鑰
    - name: String, 名稱
    - passkey: String, 通行密鑰公鑰
- password_hash: String, 密碼雜湊值
- otp_key: String, 生成一次性驗證碼所用的 secret key, 可用於生成 time-based OTP 和 counter-based OTP
- otp_count: Int32, counter-based OTP 次數紀錄
### system_settings
- item_code_required: Int32, 物品編號必填, 1: Enable; 0: Disable
- verify_before_reserve: Int32, 預約表單送出前需通過驗證, 1: Enable; 0: Disable
- anonymous_user_reserve: Int32, 開放匿名使用者預約, 1: Enable; 0: Disable

---
← 上一節 Previous  
[2. 整體描述 Overall Description](./2_overall_description.md)

下一節 Next →  
[4. 圈圈圈 OOO]()

















# 開發規範 Developing Regulation
## 目錄 Table of Contents

---

## Git
### Commit
