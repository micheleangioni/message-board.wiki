### Notification Facade

The `MbNotifications` contains all main methods you need to handle Notifications

**Send a Notification**

    MbNotifications::sendNotification($receiverId, $fromType = null, $senderId = null, $type = null, 
                                      $text, $picUrl = null, $url = null, array $extra = [])
    
    - $receiverId is the id of the User who **receives** the notification;
    - $fromType can be used to identity the type of sender. Can be null;
    - $senderId is the id of the User who **sends** the notification. It can be left null to indicate a "system" notification;
    - $type can be used indicate the type of notification. Can be null;
    - $text is the text of the notification;
    - $picUrl can be used to send an image url of the sender for the notification. In order to use this feature, the User model must implement the `MicheleAngioni\MessageBoard\Contracts\MbUserWithImageInterface` interface;
    - $url can be used to set an url associated with the notification;
    - $extra is an array of extra information that will be converted to json and saved in the database.

**Read a Notification**

    MbNotifications::readNotification($idNotification)
    
**Retrieve all Notifications of a given User**

    MbNotifications::getUserNotifications($toId)
    
**Read all Notifications of a given User**

    MbNotifications::readAllNotifications($toId)

**Delete old Notifications**
    
If you want to create a cron job which regularly deletes old Notifications, you can use the following method

    MbNotifications::deleteOldNotifications($datetime)
    
    - $datetime is a datetime in 'Y-m-d H:i:s' format

### User Notifications

Given a $user model, you have the following methods available

**Retrieve all User Notifications**

    $user->getNotifications($limit = null, $page = 1, $order = 'desc')
    
**Retrieve unread User Notifications**

    $user->getNotificationsNotRead($limit = null, $page = 1, $order = 'desc')
    
**Retrieve last User Notification**

    $user->getLastNotification($type = null)
    
**Count User unread Notifications**

    $user->countNotificationsNotRead($type = null)

**Read last Notifications**

    $user->readLimitNotifications($numbers = 10, $order = 'desc')
    
**Read all User Notifications**

    $user->readAllNotifications()

**Delete last Notifications**

    $user->deleteLimitNotifications($numbers = 10, $order = 'desc')

**Delete all User Notifications**

    $user->deleteAllNotifications()