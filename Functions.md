## What are functions ?

Functions are pure javascript code which allows advanced modification of requests. Functions work in similar manner as Environment Variables and differ in just 2 respects
1. Functions are defined globally (i.e. they are not affected by change in Active Environment)
2. Functions can make use of Javascript to do advanced transformation of requests (c.f. Environment variables do basic substitutions of variables for values)

## Functions API Basics
1. All functions are defined as `async` so you must be familiar with [async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) api of javascript
2. All core Javascript API's are available except `document` and `window` API's (see Security Considerations)
3. The client's data is exposed with various global functions (see List of Core Functions)

## List of Core functions
### getRequestUrl
> Function Signature - ` getRequestUrl(requestName) `

> Arguments - name of the request (eg. My Request)

> Result - returns url of the request

> Example usage
``` 
return getRequestUrl("My Request") 
``` 
> Example result
```
http://yoururl.com/42/
```
***

### getRequestBody
> Function Signature - ` getRequestBody(requestName) `

> Arguments - name of the request (eg. My Request)

> Result - returns body of the request

> Example usage
``` 
return getRequestBody("My Request") 
``` 
> Example result
```
param1=value1&param2=value2
```
***

### getRequestHeaders
> Function Signature - ` getRequestHeaders(requestName) `

> Arguments - name of the request (eg. My Request)

> Result - returns request headers

> Example usage
``` 
return getRequestHeaders("My Request") 
``` 
> Example result
```
[{name:'myheader1', value:'headervalue1'}]
```
***


### getResponseBody
> Function Signature - `getResponseBody(requestName, jsonpath) `

> Arguments - name of the request (eg. My Request), optional jsonpath query string to extract data from json

> Result - returns raw body of the request

> Example usage
``` 
return getResponseBody("My Request") 
``` 
> Example result
```
Raw response body
```
***

### getResponseHeaders
> Function Signature - `getResponseHeaders(requestName) `

> Arguments - name of the request (eg. My Request)

> Result - returns array of response headers

> Example usage
``` 
return getResponseHeaders("My Request") 
``` 
> Example result
```
[{name:'Content-Type', value:'application/json'}]
```
***

### nonce
> Function Signature - `nonce()`

> Result - returns a random string

> Example usage
``` 
return nonce() 
``` 
> Example result
```
a1d21d3duj
```
***

### md5
> Function Signature - `md5(string)`

> Arguments - string to encode

> Result - returns md5 encoded string

> Example usage
``` 
return md5("stringtoencode") 
``` 
> Example result
```
4d08d7e67f22273b294ab1bf9ab5dc10
```
***

## Advanced usage example
Use case Extract `access_token` from a response and use it in header in another request
**Sample function**
```
function extractedToken(){
// extract access token from My Request
  const access_token = await getResponseBody('My Request', '$.access_token');
  return access_token;
}
```
To use this token in a different request, simply write `{{extractedToken}}` as you would with environment variables


## Security Considerations
Running arbitrary javascript code in browser opens up possibility of XSS. Functions mitigate this by
1. There is no access to `document` or `window` object. (i.e. calling `window.alert` or `document.cookie` will fail silently)
2. Functions have a timeout of 5 seconds after which they are terminated (so infinite loops or recursions will be terminated after 5 seconds)

### Shortcomings
1. There is no memory limit enforced so functions can consume as much memory as the browser permits




