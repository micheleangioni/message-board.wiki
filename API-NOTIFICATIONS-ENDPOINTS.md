To enable the notification endpoints, set the `notifications` key to true in the `ma_messageboard.php` config file.

### Retrieving a User Notifications

**Endpoint**

    GET /api/v1/notifications

**Data Receivable**

    'limit' => 'integer|min:1|max:100'

**Authentication Header**

    Required

**Data Returned**

    Notifications Array


### Read a Notification

**Endpoint**

    PUT /api/v1/notifications/{id}

**Authentication Header**
    Required


### Read all User Notifications

**Endpoint**

    DELETE /api/v1/ notifications/read-all

**Authentication Header**

    Required

N.B. The `/api` prefix in the url can be customized by changing the `api_prefix` key to true in the `ma_messageboard.php` config file.
