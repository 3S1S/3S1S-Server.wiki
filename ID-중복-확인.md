## ID 중복 확인

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| POST   | /checkid| ID 중복 확인 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### 요청 바디

```json
{
     "id": "test123",
}
```

### 응답 성공
#### 회원가입
```json
"message": "생성 가능한 ID입니다.",
"is_valid": true

"status": 201,
```

#### ID 중복
```json
"message": "동일한 ID가 존재합니다.",
"is_valid": false

"status": 400
```



### 응답 실패

```json
    "status": 500,
    "message": "Internal server error"
```