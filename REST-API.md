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
|Name|Type|Description|value|
|---|---|---|---|
|action|string||createUser|
|prename|string||John|
|surname|string||Walter|
|password|string|min 15 chars (letters **and **numbers **and **symbols|
```
{
action: "createUser",

}
```