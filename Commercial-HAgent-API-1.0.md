#Commercial HAgent REST API 1.0
The sections below provide a comprehensive listing of the REST resources exposed by Commercial version of HAgent.  
Questions related to the licensing or purchase of this decision can be discussed by email <andrey@scopenco.net>

[TOC]
##ACCOUNT
###Create account
__Description__: Create virtual account, used for assign resources.  
__Sample Output__:
```json
# Create account a1000 with preset tarif1
GET /api/v1/?module=account&func=create&account=a1000&preset=tarif1
{
    "status": "ok",
    "status_msg": "Account a1000 created"
}
```
###Remove account
__Description__: Remove account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
# Remove account a1000
GET /api/v1/?module=account&func=delete&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 removed"
}
```
###Lock account
__Description__: Disable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
# Disable account a1000
GET /api/v1/?module=account&func=lock_on&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```
###Unlock account
__Description__: Enable account with all assigned resources (domains, databases, etc.).  
__Sample Output__:
```json
# Enable account a1000
GET /api/v1/?module=account&func=lock_off&account=a1000
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```
###Change preset for account
__Description__: Change preset(tariff) for account.  
__Sample Output__:
```json
# Change preset for account a1000 to tarif2
GET /api/v1/?module=account&func=preset&account=a1000&preset=tarif2
{
    "status": "ok",
    "status_msg": "Account a1000 modified"
}
```
##WWW
###Create http virtual host
__Description__: Create http virtual host and assign to account.  
__Notes__: Support disable restart httpd for multiple creation (&restart=0). It's possible to set PHP version (&fcgi=php53)  
__Sample Output__:
```json
# Create virtual host for domain domain.com, ftp login a1000_1 with password test, assign to account a1000
GET /api/v1/?module=www&func=domain_add&account=a1000&login=a1000_1&passwd=test&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com created"
}
```
###Remove http virtual host
__Description__: Remove http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple removing (&restart=0).  
__Sample Output__:
```json
# Remove virtual host domain.com with assigned ftp account
GET /api/v1/?module=www&func=domain_del&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com removed"
}
```
###Lock http virtual host
__Description__: Disable http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple locking (&restart=0).  
__Sample Output__:
```json
# Disable virtual host domain.com, ftp account remain active.
GET /api/v1/?module=www&func=domain_lock_on&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
###Unlock http virtual host
__Description__: Enable http virtual host with assigned resources (subdomains, aliases).  
__Notes__: Support disable restart httpd for multiple unlocking (&restart=0).  
__Sample Output__:
```json
# Enable virtual host domain.com
GET /api/v1/?module=www&module=www&func=domain_lock_off&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
###Enable awstats for virtual host
__Description__: Activate awstats statistics for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
# Activate web statistics Awstats for domain domain.com
GET /api/v1/?module=www&func=domain_stats_on&stats=awstats&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
###Enable webalizer for virtual host
__Description__: Activate webalizer statistics for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
# Activate web statistics Webalizer for domain domain.com
GET /api/v1/?module=www&func=domain_stats_on&stats=webalizer&domain=domain.com
{
    "status": "ok",
    "status_msg": "Domain domain.com modified"
}
```
###Disable web stats for virtual host
__Description__: Disable web statistics (awstats/webalizer) for virtual host.  
__Notes__: Support disable restart httpd for multiple tasks (&restart=0).  
__Sample Output__:
```json
# Disable any web statistics for domain domain.com
GET /api/v1/?module=www&func=domain_stats_off&domain=domain.com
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