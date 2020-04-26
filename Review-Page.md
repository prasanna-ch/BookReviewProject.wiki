Welcome to the BookReviewProject wiki!
# Functionality:
* User can login using his/her credentials.
* Has an option to search for a book, view it and at last can rate and review it.
* Users have different fields to give both ratings and reviews.
* After giving all those, by clicking the submit button, the data will be stored and displayed.
* A user can give review and rating to a particular book only once.
* If he/she tries to give more than one, The page will show an error message.
* User has a privilege to give reviews to multiple books and one book could have reviews from multiple users.

# Implementation:
* Once the input was given by the user, it is stored in a table called "Reviews" along with the username, book-id to which the user wants to give the review and also the rating given for that book.
* This helps the page to take only one rating and review from a user.
* If the user was giving the review to a book for the first time, input fields for both reviews and ratings are displayed for him/her.
* For the second time, he/she are able to view the review given before.