## List of all the routes in our application ordered by HTTP verbs

\* : indicates a route that requires an authenticated user

\# : indicates a route that requires that the user authenticated owns the resource

### With any HTTP verbs :
 
       / : root of the website

### With GET :

       /articleDetail : display all the articles
       /articleDetail/{id} : display the article corresponding to the id integrated in the website default view
       /articleDetail/small/{id} : display the article corresponding to the id alone (without any header or footer)
       /articleDetail/preview/{id} : display the article corresponding to the id like above but in a smaller version
      */articleDetail/create : display the form for create a new article
      #/articleDetail/{id}/edit : display the form for edit the article corresponding to the id

       /user : display all the user
       /user/{id} : display the profile of the user corresponding to the id
      */user/create : display the form for create a new user (inscription form)
      #/user/{id}/edit : display the form for edit the user corresponding to the id

       /login : display the login form
       /auth/login : like above
      */auth/logout : logout the user

       /password/remind : display the remind password form
       /password/reset/{token} : display the reset password form, the password reset request will be accepted only if the token is valid. The link including the valid token is send by email by the remind password form

       /articleComment : display all the articles comments but must be accessed via the article view
       /articleComment/{id} : display the article comment corresponding to the id but must be accessed via the article view
      */articleComment/create : display the form for create a new article comment but must be accessed via the article view

       /userComments : display all the user comments but must be accessed via the user view
       /userComments/{id} : display the user comment corresponding to the id
      */userComments/create : display the form for create a new user comment but must be accessed via the user view
       /allUserComment/{id} : display all the comments of the user (the receiver, not the one who wrote it) corresponding to the id

      */contact : display all the contact to the authenticated user
       /contact/{id} : display the contact corresponding to the id but must be accessed via the user view
       /contactList/{id} : display all the contacts of the user corresponding to the id

      */articleFavorite : display all the favorites articles to the authenticated user
       /articleFavorite/{id} : display the favorite article corresponding to the id but must be accessed via the user view
       /articleList/{id} : display all the favorites articles of the user corresponding to the id

### With POST :

       */articleDetail : store the article created with the creation form (.../create) 
       */user : store the user created with the creation form (.../create) 
       */articleComment : store the article comment created with the creation form (.../create) 
       */userComments : store the user comment created with the creation form (.../create) 
       */contact : store the contact created with the creation form (.../create) 
       */articleFavorite : store the favorite article created with the creation form (.../create) 

       */upVote : add a vote to an article

       */report : report an user

       /auth/login : log in the user if the pseudo and the password are correct, otherwise redirect to the login form with the input
      */auth/logout : log out the user

       /password/remind : send a email to the user with a link for reset his password
       /password/reset : if the token is valid, reset the password

### with PUT/PATCH :

       #/articleDetail/{id} : update the article edited with the edition form (.../{id}/edit)
       #/user/{id} : update the user edited with the edition form (.../{id}/edit)

### with DELETE :

       #/articleDetail/{id} : delete the article corresponding to the id
       #/user/{id} : delete the user corresponding to the id
       #/contact/{id} : delete the contact corresponding to the id
       #/articleFavorite/{id} : delete the favorite article (only the "mark") corresponding to the id
