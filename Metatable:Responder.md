No description available at the moment.
###Available methods:

[responder:send()](#respondersend())

[responder:getRequestBody()](#respondergetRequestBody())

[responder:setResponseBody()](#respondersetResponseBody())

[responder:getRequestField()](#respondergetRequestField())

[responder:setResponseField()](#respondersetResponseField())

[responder:getRequestMethod()](#respondergetRequestMethod())

[responder:setResponseStatus()](#respondersetResponseStatus())

[responder:getRequestURL()](#respondergetRequestURL())


***

<a name="respondergetRequestBody()"/>
###### responder:getRequestBody()
> **Description:** Returns a string with the HTTP request body

> **Parameters:** N/A

> **Returns:** string with the request body 
> **Example:** 
```Lua
local body = responder:getRequestBody()
local request = json.decode(body)
-- Do stuff with request
```
> **Added in version:** 1.3

***

<a name="respondersend()"/>
###### responder:send()
> **Description:** Attempts to send the currently set HTTP response to the remote peer.

> **Parameters:** N/A

> **Returns:** N/A
> **Example:** 
```Lua
responder:setResponseStatus(204, 'No Content')
responder:send()
return true -- By default sends are implicit, returning true from the handler means you take the responsibility of sending the response yourself.
```
> **Added in version:** 1.3

***

<a name="respondersetResponseBody()"/>
###### responder:setResponseBody(body)
> **Description:** Sets the content of the HTTP response.

> **Parameters:** body - string containing the response content.

> **Returns:** string with the request body 
> **Example:** 
```Lua
local body = json.encode({hello='world'})
responder:setResponseBody(body)
```
> **Added in version:** 1.3


***