## 프로젝트 목록

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| GET   | /todos| ToDo 목록 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### Query Params

| KEY | VALUE | 
| ------ | --------------- | 
| project   | 조회할 ToDo의 프로젝트 id| 
| state   | 조회할 ToDo의 상태 id| 

### 응답 성공
```json
{
    "todo_list": [
        {
            "id": 1,
            "project_id": 1,
            "writer_id": "test_user1",
            "title": "초기설정",
            "description": "프로젝트 진행을 위한 초기설정",
            "state": 0,
            "start_date": "2021-11-10",
            "end_date": "2021-11-15",
            "d-day": "D - 1",
            "participants": [
                {
                    "id": "test_user1",
                    "name": "홍길동"
                },
                {
                    "id": "test_user2",
                    "name": "김철수"
                }
            ]
        },
        {
            "id": 2,
            "project_id": 1,
            "writer_id": "test_user2",
            "title": "회원가입",
            "description": "회원가입 UI 설계",
            "state": 0,
            "start_date": "2021-11-12",
            "end_date": "2021-11-16",
            "d-day": "D - Day",
            "participants": [
                {
                    "id": "test_user2",
                    "name": "김철수"
                }
            ]
        }
    ]
},

"status" : 200
```

### 응답 실패

```json
    "status": 500,
    "message": "Internal server error"
```