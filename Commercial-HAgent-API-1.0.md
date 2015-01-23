<h3 id="contents">Commercial HAgent REST API 1.0</h3>
====

The sections below provide a comprehensive listing of the REST resources exposed by Commercial version of HAgent. 
Questions related to the licensing or purchase of this decision can be discussed by email <andrey@scopenco.net>

TABLE OF MODULES
* [API 1.0](#api_1_0)
    * [MODULES](#modules)
        * [ACCOUNT](#accoumt)
            * [Create Account](#create-account)
            * [Remove Account](#remove-account)
            * [Lock Account](#lock-account)
            * [Unlock Account](#unlock-account)
            * [Change Account Preset](#change-preset-for-account)
        * [WWW](#www)
            * [HttpDomain](#httpdomain)
                * [Create](#create_httpdomain)
                * [Remove](#remove_httpdomain)
                * [Lock](#lock_httpdomain)
                * [Unlock](#unlock_httpdomain)
                * [Activate Awstats](#awstats_httpdomain)
                * [Activate Webalizer](#webalizer_httpdomain)
    * [ERROR RESPONSES](#error-responses)


<h1>API 1.0</h1>
=
<h2>MODULES</h2>
=
<h3>ACCOUNT</h3>
=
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
=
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
=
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
=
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
=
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
=
<h3>WWW</h3>
=
<h4>Create http virtual host</h4>
__Description__: Create http virtual host and assign to account.  
__Notes__: Support disable restart httpd for multiple creation (&restart=0). It's possible to set PHP version (&fcgi=php53) and php.ini (&fcgiconf=/tmp/tetmpXXXXXX)  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_add&account=a1000&login=a1000_1&passwd=test&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com created"
}
```
=
<h4>Remove http virtual host</h4>
__Description__: Remove http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple removing (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_del&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com removed"
}
```
=
<h4>Lock http virtual host</h4>
__Description__: Disable http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple locking (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_lock_on&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
=
<h4>Unlock http virtual host</h4>
__Description__: Enable http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple unlocking (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&module=www&func=domain_lock_off&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
=
<h4>Enable awstats for virtual host</h4>
__Description__: Activate awstats statistics for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_stats_on&stats=awstats&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
=
<h4>Enable webalizer for virtual host</h4>
__Description__: Activate webalizer statistics for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_stats_on&stats=webalizer&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
=
<h4>Disable web stats for virtual host</h4>
__Description__: Disable web statistics (awstats/webalizer) for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
GET /api/v1/?module=www&func=domain_stats_off&domain=host1.dev.mchost.ru
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```






<h2>ERROR RESPONSES</h2>
In case of an error, HAgent will return an error response in JSON format. The response contains status code and error message.  
For example, a badly formatted API call would return response below:
```json
{
    "status": "err",
    "status_msg": "uri has wrong format"
}
```