**Delete user by Id**
---
Marks user IsDeleted is true
* **URL**
    
  /api/users/{id}/soft
    
* **Method**
    
  `DELETE`
    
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
    Deleted successfully
      
* **Error Response:**
      
  None


**Restore user by Id**
---
Marks user IsDeleted is false
* **URL**
    
  /api/users/{id}/restore
    
* **Method**
    
  `PATCH`
    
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
    Restored successfully
      
* **Error Response:**
      
  None
