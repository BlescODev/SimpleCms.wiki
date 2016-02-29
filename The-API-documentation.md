# The API documentation

## Page
###`GET: /pages/<route>.scms`
Returns the page specified via the `route` parameter.
###`GET: /pages/<route>`
Returns the paths of each page in the specified source directory.
###`POST: /pages/<route>.scms`
Expects a page in the Request-Body.

Adds the specified page at the specified location.
###`DELETE: /pages/<route>.scms`
Deletes the media at the specified location.


## Media
###`GET: /media/<route>.*`
Returns the media specified as `route` parameter.
###`GET: /media/<route>`
Returns the paths of each file in the specified source folder.
###`POST: /media/<route>.*`
Expects a file in the Request-Body.

Adds the specified media at the specified location.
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
