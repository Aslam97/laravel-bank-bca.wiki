### Facades

```php
use BcaAPI;

$getToken = BcaAPI::service('Authentication')
    ->AccessToken()
    ->toJson();
```

### Helper

```php
$getToken = bcaapi()
    ->service('Authentication')
    ->AccessToken()
    ->toJson();
```

Instead of requesting `access_token` everytime you make an API call. you should put the access token (first time you generate token) in your database. later you can check if token exists and not expired. then use token from database.

```php
$getToken['access_token'];
$getToken['expires_in'];
```