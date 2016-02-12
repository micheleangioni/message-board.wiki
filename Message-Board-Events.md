Several events are fired when main Message Board operations occur:

**New Post**

    MicheleAngioni\MessageBoard\Events\PostCreate

**Deleted Post**

    MicheleAngioni\MessageBoard\Events\PostDelete

**New Comment**

    MicheleAngioni\MessageBoard\Events\CommentCreate

**Deleted Comment**

    MicheleAngioni\MessageBoard\Events\CommentDelete

**New Like**

    MicheleAngioni\MessageBoard\Events\LikeCreate

**Deleted Like**

    MicheleAngioni\MessageBoard\Events\LikeDestroy

**Banned User**

    MicheleAngioni\MessageBoard\Events\UserBanned

This way creating custom listeners in your application is straightforward. 
Take a loot at the [Laravel Event system](https://laravel.com/docs/master/events).