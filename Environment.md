## What are environments ?
Environments is a way to define variables to be used in requests. They are plain strings which when referred in requests are substituted for the their values depending on the active environment

## How to use them in requests ?

Just like the functions, you simply wrap the the variable in 3 backticks ``` and when the request is created the variable is replaced with its value

For eg. If you have a environment structure like this

|Variable|Production|Testing|
|-|-|-|
|user_id|42|84|

Now when you write **```{{user_id}}```** anywhere in your request, it will be replaced with ```42``` if the active environment is ```Production```

_Example in URL_
```
http://yoururl.com/{{user_id}}/mypath
```
if active environment is ```Production``` the url will get converted to 
``` 
http://yoururl.com/42/mypath
``` 
and if active environment is ```Testing```  the url will get converted to 
```
http://yoururl.com/84/mypath
``` 

## Where can they be used

The variables can be used in
1. URL (path and query)
2. Headers (any field)
3. Authentication (any field)
4. Body - Multipart Body
5. Body - Form Data
6. Functions


## What are special variables
Special variables, when defined are used automatically at the specified places

List of special Variables

| Variable Name | Used |
| - | - |
| baseurl| appends the value at the beginning of the url |
| useragent | sets the User-Agent header field of the request |

