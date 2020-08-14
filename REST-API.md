# REST API
## Authentication
Authentication and Authorization is done through the Header
```
authorization: SHA265(concat(API_Key,epochtime)
```
The JSON body must contain the following values:

```
timestamp: epoch TS
tenantId: respective Tenant ID
action: respective action
```


## REST Calls
### Create new User
```
{
action: "createUser",

}
```