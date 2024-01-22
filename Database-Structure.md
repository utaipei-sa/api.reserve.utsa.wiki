Using **MongoDB**  

Database: utsa  
Collections (Tables):
- `users`
    - _id
    - name
    - email
    - passkeys []
        - name
        - public_key
- `reservations`
    - _id
    - organization: 個人 individual
    - contact
    - email
    - space []
        - _id
    - item []
        - _id
    - note
- `spaces`
    - _id
    - name: 名稱
        - zh-tw: 繁體中文(台灣)
        - en: 英文
- `items`
    - _id
    - name: 名稱
        - zh-tw: 繁體中文(台灣)
        - en: 英文
- `spaces_reserved_time`
    - _id
    - space_id: 場地 ID
    - start_datetime: 時段開始時間
    - duration: 時段時長
    - reserved: 1(被借用) / 0(未被借用)
- `items_reserved_time`
    - _id
    - item_id: 物品 ID
    - start_datetime: 時段開始時間
    - duration: 時段時長
    - reserved_quantity: 借用數量

---
← [APIs](https://github.com/utaipei-sa/reserve.utsa/wiki/APIs)  
→ [Home](https://github.com/utaipei-sa/reserve.utsa/wiki/Home)  