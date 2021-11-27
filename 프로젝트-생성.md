## 프로젝트 생성

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| POST   | /projects| 프로젝트 생성 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### 요청 바디

```json
{
    "title": "소프트웨어 공학",
    "team": "삼성일식",
    "description": "소프트웨어 공학 프로젝트",
    "subject": "소프트웨어 공학",
    "purpose": "교과 프로젝트",
    "img_url": "",
    "creator": "user1"
}
```

### 응답 성공
```json
{    
    "message": "프로젝트 생성 성공"
},

"status" : 201
```

#### 필수항목 미입력
```json
{
    "message": "필수 항목을 모두 입력하세요." 
},

"status" :210
```

### 응답 실패

```json
"status": 500,
"message": "Internal server error"
```