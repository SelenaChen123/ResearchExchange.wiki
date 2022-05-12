## Log In
ClassName.java

**authenticateUser( )** - POST  `/login`

Authenticate the users.

Data Details:

    Body: email, password
    Response: ResponseEntity with a success or error message about authenticating the user

***
## Sign Up
ClassName.java

**signUpUser( )** - POST  `/signup`

Creates the users with the provided email and password.

Data Details:

    Body: email, password, confirmation_password
    Response: ResponseEntity with a success or error message about signing up the user.

***
## View All Posts
ClassName.java

**viewAllPost( )** - GET `/posts`

Retrieves the list of all the posts in the system.

Data Details:

    Body: None
    Response: ResponseEntity with a List<Post>.

***
**viewPostByTag( )** - GET `posts?tag={tags}`

Retrieves the list of all the posts associated in the system with the specified tag(s).

Data Details:

    Body: A List<String> containing all the tags needed on the post.
    Response: ResponseEntity with a List<Post> which contains the specified tags.

***

**viewPostByCategory( )** - GET `/posts?categories={categories}`

Retrieves the list of all the posts in the system associated with the specified category.

Data Details:

    Body: A String mentioning the category to filter the post.
    Response: ResponseEntity with a List<Post> which contains the posts filtered by the category.

***