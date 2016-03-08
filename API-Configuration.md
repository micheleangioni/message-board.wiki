First of all, you need to install [tymondesigns/jwt-auth package]( https://github.com/tymondesigns/jwt-auth) and configure it. For reference, take a look at the package [wiki](https://github.com/tymondesigns/jwt-auth/wiki) . Remember to register both Middlewares in `app/Http/Kernel.php` under the `$routeMiddleware` property. And the auth model defined in the package config file must the same defined in the `ma_messageboard.php` config file in the `model` key.

Then you need to add the Message Board API Service Provider in the `app.php` config file, under the providers array

    'MicheleAngioni\MessageBoard\Providers\MessageBoardAPIServiceProvider'

If you wish to use the Message Board Authentication API (see below), you need to install [Graham Campbell’s Throttle package](https://github.com/GrahamCampbell/Laravel-Throttle) and set the cache driver it should use.

Then you need to enable the API in the `ma_messageboard.php` config file by managing the following keys under the `api` array:

**Middlewares**

    'middlewares' => [
        'auth' => 'jwt.auth',
        'refresh' => 'jwt.refresh'
    ],

The `middlewares` array defines the two Middlewares used to authenticate the user (by validating the token) and refresh an expired token.  The first one is used in ALL endpoints, except the two authentication endpoints, while the second is used only in the refresh token endpoint.

The default values correspond to the ones provided with the tymondesigns/jwt-auth package. You can choose to use your own instead.

**Authentication**

    'authentication' => true,

The `authentication` key enables the two authentication endpoints:
	
1. One to retrieve the token by authenticating the user
2. One to refresh the token

For further details about these endpoints see the related page.

**Notifications**

    'notifications' => true,

The `notifications` key enables the notification endpoints.

**API v1**

    'v1_enabled' => true,

In order to provide future backward compatibility, and maybe more versions of the same API at the same time, a simple API versioning has been chosen. At the moment, only v1 is present and this key acts as a general switch for ALL API endpoints.

**Route Prefix**

    'api_prefix' => '/api',

Prefixing the API routes is often a good practice. Here you can customize the prefix. An empty string means no prefix at all.

**Error Logging**

    'log_errors' => true,

When this key is set to true, all errors occurring while using the API which end in a 5xx response code will be logged by using the default Laravel `Log` façade.
