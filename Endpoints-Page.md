# Endpoints

Description of the endpoint available in the application

| URI | Inputs | Outputs | Scope | Description |
| --- | ------ | ------- | ----- | ------ |
| POST /api/users |$fileRequest |  $file 202 Created | write | create user |
| GET /api/auth/active.account/:token | token sended to email | 200 OK | write | active account of user |
| POST /api/auth/login | $loginRequest | 
   

**fileRequest**
```json
{
    "username": "james.java01",
    "firstName": "james",
    "lastName": "gosling",
    "numEmployee": 89678945,
    "email": "test@test.com",
    "password": "Admin123#"
}
```

**file**
```json
{
    "username": "james.java01",
    "firstName": "james",
    "lastName": "gosling",
    "numEmployee": 89678945,
    "email": "test@test.com",
    "password": "Admin123#"
}
```