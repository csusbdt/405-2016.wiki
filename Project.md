## Instructions

Create a single-page blogging system that has the following characteristics.

* Each authenticated user can edit a single-page blog.
* The main page of the system shows a list of blogs.  The user clicks on a blog in this list to view the individual blog.
* If a user owns the blog he is viewing, then he can edit the blog text and insert comments.
* If a user does not own the blog he is viewing, then he can only insert comments.

To make this project simple, pre-populate the database with at least 3 users.  You don't need to create the functionality whereby user accounts are created.

Use PHP PDO's and React in your solution.  Make sure the design of your system is consistent with React patterns.  To do this, study [Thinking in React](http://facebook.github.io/react/docs/thinking-in-react.html) as well as other React documentation.  

Put all of your work in a folder named _project_.  Create a database named _project_ for this assignment.

Make sure that you do not mix React patterns with non-React patterns.  Your entire system should be designed around React.  Read [Thinking in React](https://facebook.github.io/react/docs/thinking-in-react.html) and other documentation to understand how to do this.

I'm not sure whether this application should be a _single page Web app_, which would mean there is one page load in the browser and all successive interactions with data from the database is done through ajax.  I'm thinking that maybe the edit function for a blog can be a separate page load.  That means there would be 2 full page loads.  Maybe login could be a third page load.  You can make these judgements.

This is a challenging assignment so give yourself a lot of time for research and development.

## Submission

Send me an email with a link to your Cloud9 workspace.  Include your name and subject line of _project_ in the email.
