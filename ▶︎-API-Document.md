# Backend API Document

API URL : http://3.35.238.124
- http://3.35.238.124/api/auth/login
- http://3.35.238.124/api/auth/register
- http://3.35.238.124/api/auth/logout
- http://3.35.238.124/api/auth/check
- http://3.35.238.124/api/posts/
- http://3.35.238.124/api/posts/:id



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


### post API 

* [POST] 글쓰기 : 전달 데이터 {title, body, user(cookie)} [로그인한 상태일때]
* [GET] 조회 
* [GET] 특정 게시글 조회 
* [PATCH] 수정 : 전달 파라미터 {id} [로그인한 상태일때,본인글 일때]
* [DELETE] 삭제 : 전달 파라미터 {id} [로그인한 상태일때,본인글 일때]

#### /api/posts/

**[게시글 작성]**

method : POST / type : JSON

request data :

```json
{
    "title":"post title test",
    "body" :"post body test"
}
```

response data :

```json
{
    "_id": "60686261e6a34c096cf089fc",
    "title": "post title test3",
    "body": "post body test3",
    "user": {
        "_id": "6067e31ed17fd30e428c2b6a"
    },
    "publishedDate": "2021-04-03T12:41:05.188Z",
    "__v": 0
}
```



**[게시글 조회]**

method : GET / type : JSON

response data : (array)

```json
[
    {
        "user": {
            "_id": "6067e31ed17fd30e428c2b6a"
        },
        "_id": "60686261e6a34c096cf089fc",
        "title": "post title test3",
        "body": "post body test3",
        "publishedDate": "2021-04-03T12:41:05.188Z",
        "__v": 0
    },
    {
        "user": {
            "_id": "6067e31ed17fd30e428c2b6a"
        },
        "_id": "6068621ca681f809607bd701",
        "title": "post title test2",
        "body": "post body test2",
        "publishedDate": "2021-04-03T12:39:56.572Z",
        "__v": 0
    }
]
```



##### /api/posts/:id

**[특정 게시글 조회]**

methode : GET / type : JSON 

param : posts id

response data :

```json
// api url : /api/posts/6068621ca681f809607bd701

{
    "user": {
        "_id": "6067e31ed17fd30e428c2b6a"
    },
    "_id": "6068621ca681f809607bd701",
    "title": "post title test2",
    "body": "post body test2",
    "publishedDate": "2021-04-03T12:39:56.572Z",
    "__v": 0
}
```

**[특정 게시글 수정]**

methode : PATCH / type : JSON 

param : posts id

request data : 

```json
{
    "title" : "POST title PATCH",
    "body" : "POST body PATCH"
}
```

response data :

```json
// api url : /api/posts/6068621ca681f809607bd701

{
    "user": {
        "_id": "6067e31ed17fd30e428c2b6a"
    },
    "_id": "6068621ca681f809607bd701",
    "title": "POST title PATCH",
    "body": "POST body PATCH",
    "publishedDate": "2021-04-03T12:39:56.572Z",
    "__v": 0
}
```



**[특정 게시글 삭제]**

methode : DELETE / type : JSON 

param : posts id

response data : 

```json
// api url : /api/posts/6068621ca681f809607bd701

```

