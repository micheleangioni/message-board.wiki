After the installation process is complete, you can edit the `ma_messageboard.php` file in your `app/config` directory. You need to set the correct Model you want to associate a Message Board. Usually it is the Auth model used by Laravel. It will specify the "User" the Message Board will be assigned to.

Additionally, it can be useful to define a named route for your User page. An id parameter will be used as well calling the `/named_route/{id}` url.

You also need to add the `MbTrait` to your User Model, which has also to implement the `MbUserInterface` interface

    <?php

    use MicheleAngioni\MessageBoard\Contracts\MbUserInterface;
    use MicheleAngioni\MessageBoard\MbTrait;

    class User extends \Illuminate\Database\Eloquent\Model implements MbUserInterface {

        use MbTrait;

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

The `posts_per_page` key will set the default number of displayed Posts when retrieving User Posts.

The `mb_purifier_conf` array is useful to customize the escaping of Post, Comment and Notification text to be used in the views.

Several other keys are available in the config file, but they will be analyzed later in the 
