**Get all users**
---
Get collection of all surveys
* **URL**
    
  /api/users
    
* **Method**
    
  `GET`
    
* **Headers**
    
  `Authorization: Bearer token`<br/>
  `Content-Type: application/json`
    
* **URL Params**
      
  None
    
* **Data Params**
        
  None
    
* **Success Response:**
      
  * **Code:** 200<br/>
    **Content:** 
```javascript
{
  "link": "http://site.net/api/users/",
  "method": "GET",
  "message": "This method is under development",
  "response": [
    {
      "userId": 1,
      "login": "Admin",
      "firstName": "AdminFirstName",
      "lastName": "AdminLastName",
      "middleName": null,
      "role": "Admin",
      "isDeleted": false
    },
    {
      "userId": 2,
      "login": "Controller",
      "firstName": "ControllerFirstName",
      "lastName": "ControllerLastName",
      "middleName": null,
      "role": "Controller",
      "isDeleted": false
    },
    {
      "userId": 3,
      "login": "User",
      "firstName": "UserName",
      "lastName": "UserName",
      "middleName": "UserName",
      "role": "Interviewer",
      "isDeleted": false
    }
    ]
}
```
      
* **Error Response:**
      
  None
