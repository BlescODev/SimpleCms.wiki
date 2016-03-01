# The CSS endpoint specification
The media endpoint handles requests on `/css/`.
##`GET: /css/<route>`
Returns all files in the specified folder.
##`PUT: /css/<route>`
Creates a new css file.  
Expects a file - as `file` - and a name - as `name` - in the request-body.
##`GET: /css/<route>.css`
Returns the specified CSS file.
##`POST: /css/<route>.css`
Updates the specified CSS file.  
Expects a file - as `file` - in the request-body.
##`DELETE: /css/<route>.css`
Deletes the specified CSS file.
