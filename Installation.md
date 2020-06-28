### Installation
___________
**Requirements**

- PHP >= v7.0

- [mbstring](https://www.php.net/manual/en/mbstring.installation.php). Example lnstall for UNIX
`sudo apt-get install php7.0-mbstring`

_____________

**Reccomendations**

Setting php.ini

```
session.gc_maxlifetime = 0
session.gc_probability = 0 //If one site (or many sites on this framework and one instance of PHP, then set '0'). If not than leave the default value "1"
session.gc_divisor = 0 //If one site (or many sites on this framework and one instance of PHP, then set '0').  If not than leave the default value "1000"
session.use_strict_mode = 1
;session.cookie_secure = 1 // if server will worked in HTTPS only, that uncomment
session.name = "PHPSESSID"
session.use_trans_sid = off
session.cookie_samesite = 'Strict'
session.cookie_httponly = 1
```
_____________

### 1) 

`git clone git@github.com:semiromid/framework-php-1.git ./.`

or

Download [https://github.com/semiromid/framework-php-1](https://github.com/semiromid/framework-php-1)

### 2) 
Put in web folder

### 3) 
Setting web server. Web root is: `./public_html/index.php`



Recommended setting for **Apache**:


**.htaccess**
```
AddDefaultCharset UTF-8
Options +FollowSymLinks
IndexIgnore */*
RewriteEngine On
Options -Indexes

# if a directory or a file exists, use it directly
 RewriteCond %{REQUEST_FILENAME} !-f
 RewriteCond %{REQUEST_FILENAME} !-d

# otherwise forward it to index.php
RewriteRule ^(.*)$ index.php [QSA,L]
```


Recommended setting for **Nginx**:

```
server {

    ##############################################
    #                  Settings                  #
    ##############################################
    root /your_path/public_html;
    index  index.php;
    server_name [DOMAIN];
    charset utf-8;
    # client_max_body_size 1M;
    # add_header X-Frame-Options SAMEORIGIN;

    listen 80;
    # listen [::]:80 default_server ipv6only=on; ## listen for ipv6

    access_log  /var/log/nginx/access.log;
    error_log   /var/log/nginx/error.log;

    ##############################################

    location / {
        # Redirect everything that isn't a real file to index.php
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ ^/(index|debug)\.php$ {
    	fastcgi_index index.php;
    	fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
    	include fastcgi_params;
    	fastcgi_param SCRIPT_FILENAME $document_root/$fastcgi_script_name;
    	try_files $uri =404;
    }

}
```

### 4) 
Go to `/config/web.php` and setting your path to PHP of logs OR leave the default.
As example:

``` php
 'app' => [
     'error_log' => '/var/log/php/php_errors.log'
 ],
 'models' => [
     'error_log' => '/var/log/php/php_errors_validation.log'
 ],
```

### 5) 
Go to `/config/web.php` and add your IP for remote access to debug panel if you need:

`'allow_ips' => ['127.0.0.1', '::1'],`

### 6) 
Open site on base page

### 7) 
Go to Debug panel and tab button "Show - validation log". Default URL in `/config/web.php` debug panel is:  `http://your_domain.com/AdFGFggGHhhHHyhhhbfi9878IK/debug_panhel`

Look to your logs, must be 2 file log `php_errors.log` and `php_errors_validation.log`. If they was not created, check your privilege. 


