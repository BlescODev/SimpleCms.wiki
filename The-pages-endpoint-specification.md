# The pages endpoint specification
The page endpoint handles requests on `/pages/`.
##`GET: /pages/<route>`
Returns the paths of each page in the specified source directory.
##`PUT: /pages/<route>`
Creates a new page.  
Expects a route - as `route` - and a page - as `page` - in the request-body.
##`GET: /pages/<route>.scms`
Returns the page specified via the `route` parameter.
##`POST: /pages/<route>.scms`
Updates the specified page at the specified location.  
Expects a page - as `page` - in the request-body.
##`DELETE: /pages/<route>.scms`
Deletes the media at the specified location.