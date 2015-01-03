## List of all the routes in our application ordered by HTTP verbs

With any HTTP verbs :
 
/ : root of the website

With GET :

/articleDetail/{id} : display the article corresponding to the id integrated in the website default view
/articleDetail/small/{id} : display the article corresponding to the id alone (without any header or footer)
/articleDetail/preview/{id} : display the article corresponding to the id like above but in a smaller version

/user : display all the user
/user/{id} : display the profile of the user corresponding to the id
/user/create : display the form for create a new user (inscription form)
/user/{id}/edit : display the form for edit the profile of the user corresponding to the id

/login : display the login form
/auth/login : like above
/auth/logout : logout the user

/password/remind : display the remind password form
/password/reset/{token} : display the reset password form, the password reset request will be accepted only if the token is valid. The link including the valid token is send by email by the remind password form

/articleComment : TODO BUG !!!
/articleComment/{id} : TODO BUG !!!
/articleComment/create : TODO BUG !!!

/userComments : TODO BUG !!!
/userComments/{id} : display the user comment corresponding to the id
/userComments/create : TODO BUG !!!
/allUserComment/{id} : display all the comments of the user (the receiver, not the one who wrote it) corresponding to the id

/contact : display all the contact to the authenticated user
/contact/{id} : TODO BUG !!!
/contactList/{id} : display all the contacts of the user corresponding to the id

/articleFavorite : display all the favorites articles to the authenticated user
/articleFavorite/{id} : TODO BUG !!!
/articleList/{id} : display all the favorites articles of the user corresponding to the id




