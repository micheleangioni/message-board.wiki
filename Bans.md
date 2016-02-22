Message Board supports also User bans (i.e a banned User won't be able to write new posts and comments). 
A User can be banned through the `banUser()` method 

    MessageBoard::banUser(MbUserInterface $user, $days, $reason = '')  

     - $user is an instance of your User model (which must implement the MbUserInterface). 
       He/she is the user who will get banned;
     - $days is the number of days the user will be banned. 
       If the user is already banned, $days will be added to the current ban days. 
       A negative $days will shorten the ban total length, which however can't be set negative;  
     - $reason is the reason of the ban. Can be left blank.

The `MbTrait` empowers the User model of several useful methods:

**Check if a User is actually banned**

    $user->isBanned()

**Get the current Ban model**

    $user->getBan()
    
    Return NULL if the user is not currently banned.