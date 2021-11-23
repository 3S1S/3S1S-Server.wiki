## ToDo 상세조회

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| GET   | /todos/{todo_id}| ToDo 상세조회 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

#### 응답 성공

```json
{
    "todo_content": {
        "id": 59,
        "project": 4,
        "writer": "kdsvip5",
        "title": "소공 1",
        "description": "소공 1",
        "state": 2,
        "start_date": "2021-11-25",
        "end_date": "2021-11-30",
        "participants": [
            "kdsvip5",
            "test1123"
        ]
    }
},

"status": 200
```

#### 응답 실패

```json
{
    "status": 500,
    "message": "Internal server error"
}
```