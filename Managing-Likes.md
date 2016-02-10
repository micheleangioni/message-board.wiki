**Create a Like**
 
    MessageBoard::createLike($idUser, $likableEntityId, $likableEntity)
    
     - $idUser is the User who gives the like. $likableEntity is the entity which is liked: 'post' and 'comment' are supported by default;  
     - $likableEntityId is the primary id of the entity which is liked, i.e. a Post or a Comment;
     - $likableEntity is a string and can have the values `'post'` or `'comment'`.

**Delete a Like**

    MessageBoard::deleteLike($idUser, $likableEntityId, $likableEntity)
    
     - $idUser is the User who gives the like. $likableEntity is the entity which is liked: 'post' and 'comment' are supported by default;  
     - $likableEntityId is the primary id of the entity which is liked, i.e. a Post or a Comment;
     - $likableEntity is a string and can have the values `'post'` or `'comment'`.

**Check if an entity is liked**

The Post and Comment Presenters have the `isLiked()` method

    $post->isLiked()
    
    $comment->isLiked()

to check if the Post/Comment is already liked by the visiting User.