**Create a new Post**

    MessageBoard::createPost(MbUserInterface $user, MbUserInterface $poster = null, $categoryId = null, 
        $text, $banCheck = true) 
    
     - $user and $poster are instances of your User model (which must implement the MbUserInterface) respectively of the owner of the message board where the post will be posted and the poster;
       If a User writes a post on his/her own messageboard, use the same User instance of both first and second parameters; 
     - $categoryId defines the Category of the Post;
     - $text is the text of the message;
     - $banCheck states if a ban check on the poster user will be performed.  

**Retrieve a Post**

    MessageBoard::getPost($idPost)
    
    - $idPost is the Post id.

**Update a Post**

    MessageBoard::updatePost($idPost, $text, MbUserInterface $user = null)` and the `deletePost($idPost, MbUserInterface $user = NULL)

    - $idPost is the Post id;
    - $text is the Post text;
    - if $user is specified, a check will be performed if the user has the rights (i.e. owns the Post or has proper permissions (see Permissions chapter)) to update the Post. If not, a PermissionsException will be thrown.

**Delete a Post**

    MessageBoard::deletePost($idPost, MbUserInterface $user = NULL)

    - $idPost is the Post id;
    - $text is the Post text;
    - if $user is specified, a check will be performed if the user has the rights (i.e. owns the Post or has proper permissions (see Permissions chapter)) to delete the Post. If not, a PermissionsException will be thrown.