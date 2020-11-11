### API 문서 링크 : https://app.gitbook.com/@ecar1234/s/project/
- [참조문서](https://spaces-1.gitbook.io/memorylo/)

# API

## Common Error
  - 404 : Not Found
  - 500 : Internal Server Error
***
### **users**

#### **TABLE : users**

| Field     | Type         | Null | Key | Default | Extra          |
| --------- | ------------ | ---- | --- | ------- | -------------- |
| id        | int          | NO   | PRI | NULL    | auto_increment |
| nickname  | varchar(255) | NO   |     | NULL    |                |
| email     | varchar(255) | NO   |     | NULL    |                |
| password  | varchar(255) | NO   |     | NULL    |                |
| createdAt | datetime     | NO   |     | NULL    |                |
| updatedAt | datetime     | NO   |     | NULL    |                |

### **GET**

- Endpoint : **[GET]** /mypage
- Description: 유저의 session을 이용하여, 데이터베이스에 있는 정보를 제공한다. `req.session.userid`를 통해 구분한다.
- ERROR : 유저 정보를 찾을 수 없으면 **401** status를 가진다.
- Request Example:
```js
Headers : {    
  "session" : req.session.userid,
}
```
- Response Example:
```js
{    
    "id": PK
    "user_id" : { "kimcoding@naver.com", "asdf#1234", "codekim" }
    "movies" : [...movies_list ]  
    "post" : [...posts_list ] 
}
```
***
- Endpoint : **[GET]** /mypage/password
- Description: 회원정보를 변경하기 전, 본인 확인을 위해 로그인된 유저의 session을 이용하여, 비밀번호를 먼저 인증한다. 
- Request Example:
```js
Headers : {    
  "session" : req.session.userid,
}

Body : {
   "password" : "password"
}
```
- Response Example:
```js
{    
    "id": 1,
    "username": "kimcoding",
    "email": "kimcoding@naver.com",
    "password": "asdf#1234",
    "createdAt": "2020-11-11 07:50:16",
    "updatedAt": "2020-11-11 07:50:16"
}
```

***

### **POST**

- Endpoint : **[POST]** /signin
- Description: 유저가 로그인을 했을 때, 회원정보를 데이터베이스에서 확인한다. 
- Request Example:
```js
{    
    "email": "kimcoding@naver.com",
    "password": "asdf#1234",
}
```
- Response Example:
```js
{    
    "id": 1,
    "username": "kimcoding",
    "email": "kimcoding@naver.com",
    "password": "asdf#1234",
    "createdAt": "2020-11-11 07:50:16",
    "updatedAt": "2020-11-11 07:50:16"
}
```

- ERROR : 유저 정보를 찾을 수 없으면 **404** status를 가진다.

***

- Endpoint : **[POST]** /signup
- Description: 유저가 회원가입을 했을 때, 회원정보를 데이터베이스에 저장한다. input 값은 `email, nickname, password`를 받는다. 중복되는 값은 `email`로 구분한다.
- ERROR
  - 중복되는 유저면 **409 : Conflict** status를 가진다.
  - 생성을 할 수 없으면 **500** status를 가진다.

***
- Endpoint : **[POST]** /signout
- Description: 유저가 로그아웃 했을 때, session 정보를 없앤다.
