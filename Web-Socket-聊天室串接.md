1. 在連線至socket.io時，必須確保Header中包含下列欄位

```
Authorization : Bearer [你的token]
chatWith : [對方的email]
```


2. 然後使用`onMessage`接受訊息，接受的訊息會像是一個array如下 : 

```json
[{"c@gmail.com":"how are you"},{"1@gmail.com":"I am fine."},{"c@gmail.com":"holy 雪特"}]
```

3. 用`newMessage`發送訊息，僅需發送純字串
