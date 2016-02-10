**Create a Comment**

    MessageBoard::createComment(MbUserInterface $user, $postId, $text, $banCheck = true)

 - $user is an instance of your User model (which must implement the MbUserInterface) which will own the comment;
 - $postId is the post where the comment belongs;
 - $text is the text of the comment;
 - $banCheck states if a ban check on the user will be performed.

**Retrieve a Post**

    MessageBoard::getComment($idComment)
    
    - $idComment is the comment id.

**Update a Comment**

    MessageBoard::updateComment($idComment, $text, MbUserInterface $user = null)
    
    - $idComment is the comment id;
    - $text is the comment text;
    - if $user is specified, a check will be performed if the user has the rights (i.e. owns the Post or has proper permissions (see Permissions chapter)) to update the Comment. If not, a PermissionsException will be thrown.

**Delete a Comment**

    MessageBoard::deleteComment($idComment, MbUserInterface $user = null)
    
    - $idComment is the comment id;
    - $text is the comment text;
    - if $user is specified, a check will be performed if the user has the rights (i.e. owns the Post or has proper permissions (see Permissions chapter)) to delete the Comment. If not, a PermissionsException will be thrown.