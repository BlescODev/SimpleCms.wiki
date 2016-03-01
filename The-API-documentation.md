# The API documentation

## Page
###`GET: /pages/<route>.scms`
Returns the page specified via the `route` parameter.
###`GET: /pages/<route>`
Returns the paths of each page in the specified source directory.
###`PUT: /pages/<route>`
Creates a new page.

Expects a route - as `route` - and a page - as `page` - in the request-body.
###`POST: /pages/<route>.scms`
Updates the specified page at the specified location.

Expects a page - as `page` - in the request-body.
###`DELETE: /pages/<route>.scms`
Deletes the media at the specified location.


## Media
###`GET: /media/<route>.*`
Returns the media specified as `route` parameter.
###`GET: /media/<route>`
Returns the paths of each file in the specified source folder.
###`POST: /media/<route>.*`
Updates the specified media.

Expects a file - as `file` - in the request-body.

###`DELETE: /media/<route>.*`
Deletes the media at the specified location.


## Client
###`GET: /`
Returns the AngularJs application


## CSS
###`GET: /css/<route>.css`
Returns the specified CSS file.
###`GET: /css/<route>`
Returns all files in the specified folder.
###`POST: /css/<route>.css`
Adds a new CSS file.
###`DELETE: /css/<route>.css`
Deletes the specified CSS file.


## HTML
###`GET: /html/<route>`
Returns the specified HTML file.


## JS
###`GET: /js/<route>`
Returns the specified JS file
