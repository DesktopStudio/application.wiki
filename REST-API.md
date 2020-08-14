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
#### Request
|Name|Type|Description|Value (Example)|Required|
|---|---|---|---|---|
|action|string||createUser|true|
|prename|string||John|true|
|surname|string||Walter|true|
|userPrimaryName|string|needs to be a valid and registered email|john.walter@bigcorp.com|true|
|autogenPW|bool|Shall PW be autocreated?|true|true|
|password|string|min 15 chars (letters **and **numbers **and **symbols, **no **parts of username|Passw0rd$|if autogenPW == false|
|createSSO|bool|Shall SSO PW be created?|true|true|


```
{
tenantId: 123,
timestamp: 1597409907932,
action: "createUser",
prename: "John",
surname: "Walter",
userPrimaryName: "john.walter@bigcorp.com",
autogenPW: false,
password: "Passw0rd$",
createSSO: true
}
```

#### Response
```
{
userPrimaryName: "john.walter@bigcorp.com",
password: "Passw0rd$",
ssopassword: "lcyvqwern"
}
```