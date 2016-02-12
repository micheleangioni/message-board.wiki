Message Board includes a Notification system out of the box.  

In order to use it, first of all you need to add the appropriate Service Provider in the `app.php` conf file under the providers array
 
    'MicheleAngioni\MessageBoard\NotificationsServiceProvider'
 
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

When sending a new Notification, the url of the pic associated to the sender User can be attached to it. It can be useful on views or emails. To let Message Board handle it out of the box, take the following steps:

1) Your User Model must implement the `MicheleAngioni\MessageBoard\Contracts\MbUserWithImageInterface` interface. That is, it need to implement the following method

    /**
     * Return the filename of the image associated with the Model, included the extension.
     *
     * @return string
     */
    public function getProfileImageFilename();

which must return the pic file name, *including* the extension.

2) In the `ma_messageboard.php` config file you must enable them by setting the `use_model_pic` key to true

    'use_model_pic' => true,

3) In the `ma_messageboard.php`config file you need to specify the relative path to the pics under the `user_pic_path` key. For example

    'user_pic_path' => 'pics',

means the pics are stored in the `/public/pics` directory.

4) (optional) When dealing with system Notification (i.e. Notifications without a sender), the category pic will be used insteam. Use the `category_pic_path` of the `ma_messageboard.php`config file to specify the path to the Category pics. For example

    'category_pic_path' => 'pics/categories',

means the pics are stored in the `/public/pics/categories` directory.