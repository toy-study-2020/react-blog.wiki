# Backend API Document

### API ROUTER

* auth : 회원관련 API (회원가입,로그인)
* posts : CRUD API (조회, 쓰기, 수정, 삭제)

![react-blog_api_router](https://user-images.githubusercontent.com/44539224/113147795-1fa59280-926c-11eb-9e7e-d47abc0d8a35.jpeg)

### auth API 

* [POST] 로그인 : 전달 데이터 {Id, Password} 
* [POST] 회원가입 : 전달 데이터 {userId, password, name, email}
* [POST] 로그아웃 : 전달 데이터 없음
* [GET] 로그인상태 체크 

#### /api/auth/login

method : POST / type : JSON

request data : 

```json
{
    "userId" : "user Id {String}",
    "password" : "user Password {String}"
}
```

response data : 

```json
{
    "_id": "6067e31ed17fd30e428c2b6a",
    "userId": "admin",
    "name": "어드민",
    "email": "admin@admin.com",
    "__v": 0
}
```



#### /api/auth/register

method : POST / type : JSON

reqeust data :

```json
{
    "userId"  : "userId {String}",
    "password": "password {String}",
    "name"    : "name {String}",
    "email"   : "email {String}"
}
```

response data

```json
{
    "_id": "6067e31ed17fd30e428c2b6a",
    "userId": "admin",
    "name": "어드민",
    "email": "admin@admin.com",
    "__v": 0
}
```



#### /api/auth/check

method : GET / type : JSON



#### /api/auth/logout

method : POST / type : JSON