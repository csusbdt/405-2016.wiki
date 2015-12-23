## Instructions

Create a simple blog system that provides a single page blog for users.  The application allows authenticated users to edit the text in a page assigned to them but can only view the text in pages assigned to other users.  Unauthenticated users should be able to view all blog pages.  

The application should have the following pages:

* The home page, `index.php`, which contains a list of links to all the user blog pages.
* The view blog page, `viewblog.php`, which displays the blog text for the user specified in the URL as follows: `viewblog.php?u=amy`, where amy is the username of the owner of the blog text.
* The edit blog page, `editblog.php`, which lets a logged in user edit the text of their own blog page.

Put all of your work for this assignment in a folder named _blog1_ and a database also named _blog1_.

Use the PDO classes to interact with the database.  Use __PDO::prepare()__ to escape special characters to be inserted into the database.  Check that users can submit text with apostrophes(') and less than symbols (<).

## Video

* [Demonstration and discussion of this assignment, part 1](https://youtu.be/9Dm0ES94nc0)
* more to come ...

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of _blog1_ in the email.
