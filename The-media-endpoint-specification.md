# The media endpoint specification
The media endpoint handles requests on `/media/`.

##`GET: /media/<route>`
Returns the paths of each file in the specified source folder.
##`PUT: /media/<route>`
Creates a new media.  
Expects a file - as `file` - and a name - as `name` - in the request-body.
##`GET: /media/<route>.*`
Returns the media specified by the `route` parameter.
##`POST: /media/<route>.*`
Updates the specified media.  
Expects a file - as `file` - in the request-body.
##`DELETE: /media/<route>.*`
Deletes the media at the specified location.