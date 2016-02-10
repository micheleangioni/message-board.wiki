To create a new Post use the `createPost()` method

    MessageBoard::createPost(MbUserInterface $user, MbUserInterface $poster = null, $categoryId = null, 
        $text, $banCheck = true) 
    
     - $user and $poster are instances of your User model (which must implement the MbUserInterface) respectively of the owner of the message board where the post will be posted and the poster;
       If a User writes a post on his/her own messageboard, use the same User instance of both first and second parameters; 
     - $categoryId defines the Category of the Post;
     - $text is the text of the message;
     - $banCheck states if a ban check on the poster user will be performed.  

Use the `getPost($idPost)`, `updatePost($idPost, $text, MbUserInterface $user = null)` and the `deletePost($idPost, MbUserInterface $user = NULL)` methods to respectively retrieve, update and delete a Post.  

In the `updatePost` and `deletePost` methods, you can specify a User as second parameter. The system will check if the user has the rights (i.e. owns the Post or he/she has proper permissions (see below)) to update / delete it. If not, it will rise a PermissionsException.