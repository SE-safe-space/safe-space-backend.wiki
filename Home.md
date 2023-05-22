## API 명세서
#  예약
## 상담사 조회
``` kotlin
GET /COUNSELOR
```
* Response
```JSON
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"student_num" : 12345678,
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
},
{
"student_num" : 87654321,
"name" : "성춘향",
"position" : "부회장",
"sex" : "여",
"phone_number" : "010-8765-4321"
}
]
}
```

