# The API documentation

## Page
###`GET: /pages/<route>`
Returns the page specified via the `route` parameter.
###`GET: /pages/<route>/`
Returns the paths of each page in the specified source directory.
###`POST: /pages/<route>`
Expects a page in the Request-Body.

Adds the specified page at the specified location.
###`DELETE: /pages/<route>`
Deletes the media at the specified location.

## Media
###`GET: /media/<route>`
Returns the media specified via the `route` parameter.
###`GET: /media/<route>/`
Returns the paths of each file in the specified source folder.
###`POST: /media/<route>`
Expects a file in the Request-Body.

Adds the specified media at the specified location.
###`DELETE: /media/<route>`
Deletes the media at the specified location.

## Client
###`GET: /`

## CSS
###`GET: /css/<route>`
###`POST: /css/<route>`
###`DELETE: /css/<route>`

## HTML
###`GET: /pages/<route>`

## JS
###`GET: /js/<route>`
