Posts can optionally behave to Categories. You can manage Categories through the following methods

**Retrieve all Categories**

    MessageBoard::getCategories()

**Retrieve a Category**

    MessageBoard::getCategory($category)
    
    - $category can be the Category id or name.

**Create a new Category**

    MessageBoard::createCategory($name, $defaultPic = null, $private = false, MbUserInterface $user = null)
    
    - $name is the name of the Category;
    - $defaultPic is the file;
    - $private indicates if the Category Post will be private or not;
    - if $user is provided, a check will be performed if the $user has the rights to create the new Category.

**Edit a Category**
    
    MessageBoard::updateCategory($idCategory, array $attributes, MbUserInterface $user = null)

    - $idCategory is the Category id;
    - $attributes is the array of attributes;
    - if $user is provided, a check will be performed if the $user has the rights to edit the Category.

**Delete a Category**

    MessageBoard::deleteCategory($idCategory, MbUserInterface $user = null)
    
    - $idCategory is the Category id;
    - if $user is provided, a check will be performed if the $user has the rights to delete the Category.