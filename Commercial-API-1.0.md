<h3 id="contents">Commercial HAgent REST API 1.0</h3>
====

The sections below provide a comprehensive listing of the REST resources exposed by Commercial version of HAgent. 
Questions related to the licensing or purchase of this decision can be discussed by email <andrey@scopenco.net>

TABLE OF MODULES
* [API 1.0](#api_1_0)
    * [Account](#accoumt)
        * [Create](#create-account)
        * [Remove](#remove-account)
        * [Lock](#lock-account)
        * [Unlock](#unlock-account)
        * [Change preset](#change-preset-for-account)
    * [Www](#www)
        * [HttpDomain](#httpdomain)
            * [Create](#create_httpdomain)
            * [Remove](#remove_httpdomain)
            * [Lock](#lock_httpdomain)
            * [Unlock](#unlock_httpdomain)
            * [Activate Awstats](#awstats_httpdomain)
            * [Activate Webalizer](#webalizer_httpdomain)
    * [ERROR RESPONSES](#error-responses)


<h3 id="api_1_0">API 1.0</h3>

<h4>Create account</h4>
__Description__: Create virtual account, used for assign resources.  
__Sample Output__:
```json
GET /api/v1/?module=account&func=create&account=a1000&preset=tarif1
{
    "status": "ok",
    "status_msg": "Account a1000 created"
}
```

<h4>Remove account</h4>
__Description__: Remove account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=delete&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 removed"
}
```

<h4>Lock account</h4>
__Description__: Disable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=lock_on&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

<h4>Unlock account</h4>
__Description__: Enable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=lock_off&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

<h4>Change preset for account</h4>
__Description__: Change preset(tariff) for account.  
__Sample Output__:
```json
GET /api/v1/?module=account&func=preset&account=a1000&preset=tarif2
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

<h4>ERROR RESPONSES</h4>
In case of an error, HAgent will return an error response in JSON format. The response contains status code and error message.  
For example, a badly formatted API call would return response below:
```json
{
    "status": "err",
    "status_msg": "uri has wrong format"
}
```