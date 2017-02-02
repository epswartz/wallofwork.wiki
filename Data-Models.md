This is the underlying structure of the data used by the web-app.

WALL: Object  
	* ID: String, used for routing in URLs  
	* Users: Object  
		* Name: String  
		* Picture: Image  
	* Task: Object  
		* Text: String  
		* Assignees: User Objects  
		* Status: String, one of: "Unassigned", "In Progress", "In Review", or "Done"  
	* Settings: Object  
		* Access Password: Text/hashed text/whatever  
		* Admin Password: Text/hashed text/whatever  

