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
        "title": "소프트웨어 공학",
        "team": "삼성일식",
        "description": "소프트웨어 공학 프로젝트",
        "subject": "소프트웨어 공학",
        "purpose": "교과 프로젝트",
        "img_url": "",
        "leader": "user1"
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