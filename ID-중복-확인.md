## 회원가입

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
     "is_valid": "True", 
     "password": "aa1234",
     "password_check": "aa1234",
     "name": "홍길동",
     "email": "test123@gmail.com"
}
```

### 응답 성공
#### 회원가입
```json
    "status": 201,
    "message": "회원가입 성공",
```

#### 필수항목 미입력
```json
    "status": 400,
    "message": "필수 항목을 모두 입력하세요."
```

#### ID 중복
```json
    "status": 400,
    "message": "동일한 ID가 존재합니다."
```

#### 비밀번호 재입력 불일치
```json
    "status": 400,
    "message": "비밀번호가 일치하지 않습니다."
```

#### 이메일 중복
```json
    "status": 400,
    "message": "동일한 이메일로 가입한 회원이 존재합니다."
```

#### 이메일 형식 오류
```json
    "status": 400,
    "message": "이메일 형식이 옳지 않습니다."
```

### 응답 실패

```json
    "status": 500,
    "message": "Internal server error"
```