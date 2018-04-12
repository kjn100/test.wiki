Redis summary
===========

### Reference
>**redis cloud (redislabs)**  
>https://app.redislabs.com
>
>**Test redis-cli (30M free version)**  
>redis-cli -h redis-14951.c1.asia-northeast1-1.gce.cloud.redislabs.com -p 14951 -a dnxhr0601!
>
>**redis command**  
>https://redis.io/commands
>
>**카카오 '레디스, 잘못쓰면 망한다'**  
>http://www.zdnet.co.kr/news/news_view.asp?artice_id=20131119174125
>
>**redis gui tool**  
>https://redisdesktop.com/download
>

### laravel package install
https://packagist.org/packages/predis/predis


### database config sample (database.php)
```php
'redis' => [

    'cluster' => false,
    'default' => [
        'host' => env('REDIS_HOST', 'redis-14951.c1.asia-northeast1-1.gce.cloud.redislabs.com'),
        'password' => env('REDIS_PASSWORD', 'dnxhr0601!'),
        'port' => env('REDIS_PORT', 14951),
        'database' => '0',
    ],
    'session' => [
        'host' => env('REDIS_HOST', 'redis-14951.c1.asia-northeast1-1.gce.cloud.redislabs.com'),
        'password' => env('REDIS_PASSWORD', 'dnxhr0601!'),
        'port' => env('REDIS_PORT', 14951),
        'database' => '1',
    ],
],
```
### use redis session config sample (session.php)
```php
'driver' => env('SESSION_DRIVER', 'redis'),
'connection' => 'session',
```

### redis command - rename, set example
```php
$resultContents = [
    'use' => 'Y',
    'fileName' => $fileName,
    'time' => time(),
    'condition' => $condition,
    'result' => $result
];

if (Redis::exists($fileName) === 1) {
    Redis::rename($fileName, $fileName . '_Prev');
}

Redis::set($fileName, json_encode($resultContents));
```

### redis command - get example
```php
if (Redis::exists($fileName) === 1) {
    $result = (object) json_decode(Redis::get($fileName), $type);
    echo 'Use redis1(' . $fileName . ')|';
    return $result->result;
} elseif (Redis::exists($fileName . '_Prev') === 1){
    $result = (object) json_decode(Redis::get($fileName . '_Prev'), $type);
    echo 'Use redis2(' . $fileName . '_Prev)|';
    return $result->result;
} else
    return 'Use not redis';
```