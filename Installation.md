Message Board can be installed through Composer. First of all include

    "michele-angioni/message-board": "~2.0"
    
into your composer.json and run `composer update` or `composer install`.  
Then publish the Message Board config and lang files through the artisan command `php artisan vendor:publish`. It will create the `ma_messageboard.php` file in your config directory.
  
Then add the Message Board Service Provider in the `app.php` config file, under the providers array

    'MicheleAngioni\MessageBoard\Providers\MessageBoardServiceProvider'

and the MessageBoard facades in the aliases array

    'MbPermissions' => 'MicheleAngioni\MessageBoard\Facades\MbPermissions',
    'MessageBoard' => 'MicheleAngioni\MessageBoard\Facades\MessageBoard'

The `MessageBoard` Facade is provided with all main methods you need to efficiently use the Message Board.

You can now run migrations and seeding through `php artisan migrate --path="database/migrations/messageboard"` and `php artisan db:seed --class="MessageBoardSeeder"` and you are done.

**N.B** : Message Board needs [MicheleAngioni/Support](https://github.com/micheleangioni/support)'s Helpers facade to work, so be sure to register it as well in the `app.php` file under the aliases array as
                                                                                               
    'Helpers' => 'MicheleAngioni\Support\Facades\Helpers'