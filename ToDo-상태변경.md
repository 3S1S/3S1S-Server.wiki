## ToDo 상태 변경

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| POST   | /todos/change| ToDo 상태 변경 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### 요청 바디
이전 상태와 다른 상태를 입력해야함
```json
{
	"todo" : 48,
	"state" : 2
}
```

### 상태변경 성공
 상태가 완료인 ToDo ID 출력 
```json
{
    "message": [
        54,
        55,
        56,
        57,
        58
    ]
},

"status" : 201
```
### 상태변경 실패
#### 같은 상태 입력 
```json
{
    "message": "fail"
},

"status" :210
```



### 응답 실패

```json
{
    "status": 500,
    "message": "Invalid Value"
}

```