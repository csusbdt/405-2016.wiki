## Instructions

In your cse405 workspace, create a folder named _login_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _login_.  Use this database to store button clicks as described below.  All access with the database should be done using PHP PDO facilities.

Create a login page.  When the user logs in, they go to the clickme page described next.

Create a Web page that has a button that says "Click me."  Track the number of times the logged in user clicks the button.  Track the number of clicks separately for each user.  Maintain these numbers in the database. 

Require the user to login to access the clickme page.  If a user tries to access the clickme page directly, they should be redirected to the login page.

Add a logout button to the clickme page.  When the user clicks on this button, they should be logged out and directed to the login page.

If a user is logged in and they go to the login page, their browser should be redirected to the clickme page without having to log in again.

The following code is taken from the PHP website; it can be used to log out a user by destroying the current session.

~~~
<?php 
    // The following code is taken from http://php.net/session_destroy
    // It can be used to log out a user by destroying the current session.

    // Initialize the session.
    // If you are using session_name("something"), don't forget it now!
    session_start();
	
    // Unset all of the session variables.
    $_SESSION = array();

    // If it's desired to kill the session, also delete the session cookie.
    // Note: This will destroy the session, and not just the session data!
    if (ini_get("session.use_cookies")) {
        $params = session_get_cookie_params();
        setcookie(session_name(), '', time() - 42000,
            $params["path"], $params["domain"],
            $params["secure"], $params["httponly"]
        );
    }

    // Finally, destroy the session.
    session_destroy();
?>
~~~



## Video

* [Demonstration and discussion of the login assignment, part 1](https://youtu.be/F2aGHpfTTl4)
* [Demonstration and discussion of the login assignment, part 2](https://youtu.be/dZVlwo4Pwng)
* [Demonstration and discussion of the login assignment, part 3](https://youtu.be/ihll2SUWLoU)

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of _login_ in the email.