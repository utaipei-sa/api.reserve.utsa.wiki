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
    - name
        - zh-tw
        - en
- `items`
    - _id
    - name
        - zh-tw
        - en

---
← [APIs](https://github.com/utaipei-sa/reserve.utsa/wiki/APIs)  
→ [Home](https://github.com/utaipei-sa/reserve.utsa/wiki/Home)  