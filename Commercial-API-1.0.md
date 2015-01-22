<h3 id="contents">Commercial HAgent REST API 1.0</h3>
====

The sections below provide a comprehensive listing of the REST resources exposed by Commercial version of HAgent. 
Questions related to the licensing or purchase of this decision can be discussed by email <andrey@scopenco.net>

TABLE OF MODULES
* [API 1.0](#api_1_0)
    * [Account](#accoumt)
        * [Create](#create_account)
        * [Remove](#remove_account)
        * [Lock](#lock_account)
        * [Unlock](#unlock_account)
        * [Change preset](#change_preset_account)
    * [Www](#www)
        * [HttpDomain](#httpdomain)
            * [Create](#create_httpdomain)
            * [Remove](#remove_httpdomain)
            * [Lock](#lock_httpdomain)
            * [Unlock](#unlock_httpdomain)
            * [Activate Awstats](#awstats_httpdomain)
            * [Activate Webalizer](#webalizer_httpdomain)



<h3 id="api_1_0">API 1.0</h3>

<h4 id="#create_account">Create account</h4>
__Description__: Create virtual account, used for assign resources.  
__Sample Output__:
```json
GET /api/v1/?module=account&func=create&account=a1000&preset=tarif1
{
    "status": "ok",
    "status_msg": "Account a1000 created"
}
```

<h4 id="#remove_account">Remove account</h4>
__Description__: Remove account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=delete&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 removed"
}
```

<h4 id="#lock_account">Lock account</h4>
__Description__: Disable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=lock_on&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

<h4 id="#unlock_account">Unlock account</h4>
__Description__: Enable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
GET /api/v1/?module=account&func=lock_off&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

<h4 id="#change_preset_account">Change preset for account</h4>
__Description__: Change preset(tariff) for account.  
__Sample Output__:
```json
GET /api/v1/?module=account&func=preset&account=a1000&preset=tarif2
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```

