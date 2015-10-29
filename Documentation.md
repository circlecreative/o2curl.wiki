Installation
------------
The best way to install [O2CURL](https://packagist.org/packages/o2system/o2curl) is to use [Composer](https://getcomposer.org)
```
composer require o2system/o2cache:"dev-master"
```

Initializing a CURL Request
---------------------------
```php
use O2System\CURL;

$curl = new CURL;
```
> $curl will be used as an example variable at this documentation page.

GET Request
-----------
Create HTTP Request using CURL GET Method.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->get(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

POST Request
-----------
Create HTTP Request using CURL POST Method.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->post(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

Head Request
-----------
Send HEAD HTTP Request using CURL.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->head(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

Connect Request
-----------
Request Connection HTTP Request using CURL.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->connect(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

PUT Request
-----------
Send PUT HTTP Request using CURL.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->put(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

Connect Request
-----------
Send PATCH HTTP Request using CURL.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->patch(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

Trace Request
-----------
Send Trace HTTP Request using CURL.

```php
/*
 * @param string $url      Request URL
 * @param string $path     Request URI Path Segment
 * @param array  $params   Request Parameters
 * @param array  $headers  Request Headers
 *
 * @return \O2System\CURL\Factory\Response
 */
$response = $curl->trace(
    "http://domain.com/", // URL
    'request/json',  // Path URI Segment
    // Parameters
    array(
        "foo" => "hello", 
        "bar" => "world"
    ), 
    // Headers
    array(
        "Accept" => "application/json"
    )
);
```

Request Headers
-------------------
You can set default headers that will be sent on every request.

```php
/*
 * Set Header
 * 
 * @param string $header Header Name
 * @param string $value  Header Value
 *
 * @return \O2System\CURL
 */
$curl->header('HEADER', 'VALUE');

/*
 * Set Bulk Headers
 *
 * @param array $headers List of Headers
 *
 * @return \O2System\CURL
 */
$curl->headers(array(
    'Header1' => 'Value1',
    'Header2' => 'Value2'
));

/*
 * Clear Headers
 *
 * @return \O2System\CURL
 */
$curl->clear_headers();
```

Set Timeout
-----------
Set HTTP Request custom timeout value (seconds).

```php
/*
 * @param int $timeout Timeout in seconds
 *
 * @return \O2System\CURL
 */
$curl->timeout(10);
```

Set Encoding
------------
Set HTTP CURL Request encoding type.

```php
/*
 * @param string $encoding Encoding Type
 *
 * @return \O2System\CURL
 */
$curl->encoding('gzip');
```

Set User Agent
--------------

```php
/*
 * @param string $encoding Encoding Type
 *
 * @return \O2System\CURL
 */
$curl->useragent('O2CURL/1.0.0/UA');
```

Use Proxy
---------
Set the proxy to use for the upcoming request. You can also set the proxy type to be one of CURLPROXY_HTTP, CURLPROXY_HTTP_1_0, CURLPROXY_SOCKS4, CURLPROXY_SOCKS5, CURLPROXY_SOCKS4A, and CURLPROXY_SOCKS5_HOSTNAME.

```php
/*
 * @param string      $address Proxy Address
 * @param int|string  $port    Proxy Port
 * @param int|string  $type    Proxy Type 
 *                             (Available options for this are 
 *                             CURLPROXY_HTTP, CURLPROXY_HTTP_1_0, 
 *                             CURLPROXY_SOCKS4, CURLPROXY_SOCKS5, 
 *                             CURLPROXY_SOCKS4A and CURLPROXY_SOCKS5_HOSTNAME)
 * @param bool|string $tunnel  Enable/Disable Tunneling
 *
 * @return \O2System\CURL
 */
// quick setup with default port: 1080
$curl->proxy('10.10.10.1');

// custom port and proxy type
$curl->proxy('10.10.10.1', 8080, CURLPROXY_HTTP);

// enable tunneling
$curl->proxy('10.10.10.1', 8080, CURLPROXY_HTTP, true);
```

Use Authentification
--------------------
Passing a username, password (optional), defaults to Basic Authentication. The third parameter, which is a bitmask, will O2CURL which HTTP authentication method(s) you want it to use for your proxy authentication.
If more than one bit is set, O2CURL (at PHP's libcurl level) will first query the site to see what authentication methods it supports and then pick the best one you allow it to use. For some methods, this will induce an extra network round-trip.

```php
/*
 * @param string $username Authentication Username
 * @param string $password Authentication Password
 * @param int    $method   Authentication Method (Basic Authentification by default)
 *
 * @return \O2System\CURL
 */
// basic auth
$curl->auth('USERNAME', 'PASSWORD', CURLAUTH_DIGEST);
```

Use SSL Validation
------------------
You can explicitly enable or disable SSL certificate validation when consuming an SSL protected endpoint. By default is FALSE;
```php
/*
 * @param bool   $peer    Verify Peer
 * @param int    $host    Verify Host
 * @param string $cainfo  SSL Cerfificate
 *
 * @return \O2System\CURL
 */
$curl->verify(TRUE, 2);
```

Get CURL Info
-------------
Get CURL information metadata.

```php
/*
 * @param array  $options  CURL Options
 *
 * @return mixed
 */
var_dump( $curl->get_info() );
```