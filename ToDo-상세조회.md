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
        "id": 6,
        "project": 1,
        "writer" : "test_user1",
        "title": "초기 설정",
        "description": "프로젝트 진행을 위한 초기 설정",
        "state": 1
        "start_date": "2021-11-10",
        "end_date": "2021-11-12",
        "participants": [
            {
                "id": "test_user1",
                "name": "홍길동"
                "profile_url": "test_url"
            },
            {
                "id": "test_user2",
                "name": "김철수"
                "profile_url": "test_url2"
            }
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