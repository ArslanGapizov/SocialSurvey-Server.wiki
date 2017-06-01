**Change info of user by id**
---
You should send new info of a user
* **URL**
    
  /api/users/{id}
    
* **Method**
    
  `PUT`
    
* **Headers**
    
  `Authorization: Bearer token`<br/>
  `Content-Type: application/json`
    
* **URL Params**
      
  None
    
* **Data Params**
        
```javascript
{
    "userId": 3,
    "firstName": "NewName",
    "lastName": "NewLastName",
    "middleName": "NewMiddleName",
    "role": "Admin[Controller/Interviewer]",
    "passsword": "newPassword"
}
```
    
* **Success Response:**
      
  * **Code:** 200<br/>
    **Content:** 
    Updated
      
* **Error Response:**
      
  None
