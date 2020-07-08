# Authentication
Before using the API, you need to go to your settings and generate an API token.

Once you have this token, you may use any of the following methods:

## Query String
You may specify their token as an api_token query string value:

```php
$response = $client->request('GET', '/api/user?api_token='.$token);
```

### Request Payload
You may include their API token in the request's form parameters as an api_token:

```php
$response = $client->request('POST', '/api/user', [
    'headers' => [
        'Accept' => 'application/json',
    ],
    'form_params' => [
        'api_token' => $token,
    ],
]);
```
Bearer Token

You may provide their API token as a Bearer token in the Authorization header of the request:

```php
$response = $client->request('POST', '/api/user', [
    'headers' => [
        'Authorization' => 'Bearer '.$token,
        'Accept' => 'application/json',
    ],
]);
```

See the bottom of [this page](https://laravel.com/docs/6.x/api-authentication) for more information.