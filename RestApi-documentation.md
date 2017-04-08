**Registation**
---
Register user with Interviewer role by default
* **URL**

  /register

* **Method**

  `POST`

* **Headers**

  `Content-Type:application/json`

* **URL Params**

  None

* **Data Params**

```javascript
{
"login": "userLogin",
"password": "123456",
"passwordConfirm": "123456",
"firstName": "MyFirstName",
"lastName": "MyLastName",
"middleName": "MyMiddleName"
}
```

* **Success Response:**

  * **Code:** 200<br/>
    **Content:** 
```javascript
{
  "access_token": "token",
  "login": "userLogin",
  "expires_in": 3600
}
```
* **Error Response:**

  None

**Sign in**
---
Method for signing in
* **URL**

  /token

* **Method**

  `POST`

* **Headers**

  `Content-Type: application/x-www-form-urlencoded`

* **URL Params**
  
  None

* **Data Params**
    
  `login: userLogin`<br/>
  `password: 123456`

* **Success Response:**
  
  * **Code:** 200<br/>
    **Content:** 
  ```javascript
  {
    "access_token": "token",
    "login": "userLogin",
    "expires_in": 3600
  }
  ```
  
* **Error Response:**
  
    None
