Message Board includes a Notification system out of the box.  

In order to use it, first of all you need to add the appropriate Service Provider in the `app.php` conf file under the providers array
 
    'MicheleAngioni\MessageBoard\Providers\NotificationsServiceProvider'
 
You then need to add the `Notifable` trait to your User model like in the following example

    <?php

    use MicheleAngioni\MessageBoard\Contracts\MbUserInterface;
    use MicheleAngioni\MessageBoard\MbTrait;
    use MicheleAngioni\MessageBoard\Notifable;

    class User extends \Illuminate\Database\Eloquent\Model implements MbUserInterface {

        use MbTrait;
        use Notifable;

        [...]
        
        public function getPrimaryId()
        {
            //
        }
        
        public function getUsername()
        {
            //
        }
        
        [...]

Finally you need to enable them in the `ma_messageboard.php` config file by setting the `after_mb_events` key to true

    'after_mb_events' => false,

There is also a Notifications facade available, just include it in the aliases array of your `app.php` file

    'MbNotifications' => 'MicheleAngioni\MessageBoard\Facades\MbNotifications'