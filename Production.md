# Production

**1)**
**For production recommended go to** `/app/`, open console and:
```
composer dump-autoload -o
composer dump-autoload --apcu
```

**2)**
Go to in `/public_html/index.php` and comment

```
// defined('APP1_DEBUG') or define('APP1_DEBUG', true);
// defined('APP1_ENV') or define('APP1_ENV', 'dev'); 
```
