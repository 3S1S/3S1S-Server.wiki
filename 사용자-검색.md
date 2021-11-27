## 사용자 검색

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| GET   | /users/search | 사용자 검색 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### Query Params

| KEY | VALUE | 
| ------ | --------------- | 
| user   | 조회할 사람의 아이디 or 아이디의 일부분| 

## 예시 (test를 포함한 user id 검색)
| KEY | VALUE | 
| ------ | --------------- | 
| user   | test | 

### 응답 성공
```json
{
    "search_list": [
        {
            "id": "test1123",
            "name": "홍길동"
        },
        {
            "id": "test123",
            "name": "홍길동"
        }
    ]
},

"status" : 200
```

### 응답 실패

```json
    "status": 500,
    "message": "Invalid Value"
```