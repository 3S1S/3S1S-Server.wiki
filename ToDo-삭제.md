## Todo 삭제

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| DELETE | /todos/{todo} |ToDo 삭제 |

### 요청 헤더

```json
{
    "Content-Type": "application/json",
}
```

#### 응답 성공
```json
{
    "message": "ToDo 삭제 성공"
},

"status": 200
```

### 응답 실패

```json
    "status": 500,
    "message": "Internal server error"
```