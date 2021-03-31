# Backend API Document

### API ROUTER

* auth : 회원관련 API (회원가입,로그인)
* posts : CRUD API (조회, 쓰기, 수정, 삭제)

![react-blog_api_router](https://user-images.githubusercontent.com/44539224/113147795-1fa59280-926c-11eb-9e7e-d47abc0d8a35.jpeg)

### auth API 

* [POST] 로그인 : 전달 데이터 {Id, Password} 
* [POST] 회원가입 : 전달 데이터 {Id, Password, PasswordConform, Name, Email, Gender}