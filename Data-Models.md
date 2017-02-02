This is the underlying structure of the data used by the web-app.

* WALL: Object  
 * ID: String, used for routing in URLs  
 * Access Password: Text/hashed text/whatever  
 * Admin Password: Text/hashed text/whatever  
 * Users: Object Array
  * Name: String  
  * Picture: Image  
 * Tasks: Object Array  
  * Text: String  
  * Assignees: User Objects  
  * Status: String, one of: "UNASSIGNED", "PROGRESS", "REVIEW", or "DONE"  


