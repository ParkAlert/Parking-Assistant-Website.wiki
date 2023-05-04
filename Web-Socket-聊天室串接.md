1. 在連線至socket.io時，必須確保Header中包含下列欄位

```
Authorization : Bearer [你的token]
chatWith : [對方的email]
```
只要任一欄位有缺或錯誤皆會自行斷開連接


2. 然後使用`onMessage`接受訊息，接受的訊息會像是一個Object如下
 
每次發送或接受訊息都會接到

```json
{
    "name": "c@gmail.com",
    "msg": "hello~~",
    "time": "2023/5/4 下午1:36:22"
}
```
目前尚無紀錄功能，需要前端自行儲存每一次的紀錄


3. 用`newMessage`發送訊息，僅需發送純字串
