## 🚀 API Documentation

### ✓ Connecting to WebSockets

```
ws://{domainAddress}:8080/ws/chat
```

### ✓ Publish path

```
/pub/chat/message
```

### ✓ Subscribe path

```
/sub/chat/message/{chatRoomId}
```

### ✓ Create Chat Room

> POST /chat

|Attribute   	|Type   	|Required   	|Description   	|
|---	        |---	        |---	        |---	        |
|name   	|string   	|yes   	|Chat Room Name   	|

**Example Response**

```json
{
    "id": 1,
    "name": "yapp 17th"
}
```

### ✓ Retrieve Chat Rooms

> GET /chat

**Example Response**

```json
[
    {
        "id": 1,
        "name": "yapp 17th"
    },
    {
        "id": 2,
        "name": "marketing team"
    }
]
```

### ✓ Retreive Chat Messages from Chat Room

> GET /chat/{chatRoomId}

**Example Response**

```json
[
    {
        "chatRoomId": 1,
        "sender": "tester",
        "message": "hello",
        "messageType": "TALK"
    },
    {
        "chatRoomId": 1,
        "sender": "tester",
        "message": "bye",
        "messageType": "TALK"
    }
]
```