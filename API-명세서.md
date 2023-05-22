## API 명세서
#  예약
## 상담사 조회
``` kotlin
GET /counselor
```
* Response
```JSON
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"seq" : 1,
"name" : "상담사_이름1",
"profile" : "사진 정보",
"sex" : "남",
"reg_date" : "2018-01-01"
},
{
"seq" : 2,
"name" : "상담사_이름2",
"profile" : "사진 정보",
"sex" : "여",
"reg_date" : "2018-01-01"
}
]
}
```
``` JSON
FAIL { "code" : 500, "message" : "Fail" }
```
## 상담사 상세 정보 조회
``` kotlin
GET /counselor/{counselor_seq}
```
* Response
```JSON
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"seq" : 1,
"name" : "상담사_이름1",
"profile" : "사진 정보",
"sex" : "남",
"email" : "abcdef@knu.ac.kr",
"license" : "심리상담자격증",
"career" : "경북대 심리학과 교수 재직",
"review" : "정말 친절하시고 이야기를 잘 들어주세요...",
"reg_date" : "2018-01-01"
},
]
}
```
``` JSON
FAIL { "code" : 500, "message" : "Fail" }
```

## 상담사 예약하기
``` kotlin
POST /counselor/{counselor_seq}
```
* Request
```
{
"seq" : 1,
"name" : "상담사_이름1",
"memberID" : "회원ID",
"CheckList" : "내용"
}
```
* Response
```JSON
SUCCESS { "code" : 200, "message" : "Success" , "data" : }
```
``` JSON
FAIL { "code" : 500, "message" : "Fail" }
```
