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
* We use a text box field to the user in order to give the input.
* Once the input was given by the user, it is stored in a table called "Reviews" along with the username, book-id to which the user wants to give the review and also the rating given for that book.
* This helps the page to take only one rating and review from a user.
* The flow would be like - we take the user email, review from the page, check the email with all the other emails that were in the Reviews table with the same book-id.
* If the email and book-id matches with the current user's email and book-id then the page would show a message as "Review was already given" else "Thanks for the review".