## Instructions

In your cse405 workspace, create a folder named _login_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _login_.  Use this database to store button clicks as described below.  All access with the database should be done using PHP PDO facilities.

Create a login page.  When the user logs in, they go to the clickme page described next.

Use a standard HTML form to get username and password from the user.  The following code shows what a login form would look like.

~~~
<form action="login.php" method="post">
    Username: <input type="text"     value = "alice" name="username" size="36" /> <br>
    Password: <input type="password" value = "1234"  name="password" size="36" /> <br>
              <input type="submit"   value = "Submit" />
</form>
~~~

The action attribute of the form element specifies the URL that the browser should submit the form data to.  In this case, we send the form data to _login.php_ and we use the HTTP POST method to send the data, which means the browser sends the form data in the body of the HTTP request message that is sent to the server.

The code in login.php extracts the form data from the HTTP request message using the following code.

~~~
$username          = $_POST['username'];
$submittedPassword = $_POST['password'];
~~~

We use the superglobal $_POST because the form data is sent using HTTP POST method.  If we had used the HTTP GET method, the form data would be found in $_GET.  Notice that the keys _username_ and _password_ correspond to the values of the _name_ attribute in the text and password input elements in the form.

Create a Web page that has a button that says "Click me."  Track the number of times the logged in user clicks the button.  Track the number of clicks separately for each user.  Maintain these numbers in the database. 

Require the user to login to access the clickme page.  You should represent the state of being logged in by storing the username in the session under the key __username__.  The following code shows how to do this.

~~~
    // Log the user in.
    $_SESSION['username'] = $username;
~~~

If a user tries to access the clickme page directly, they should be redirected to the login page.  The following code shows one way to do this.

~~~
<?php
    session_start();
    if (isset($_SESSION['username'])) {
        header('Location: clickme.php');
        exit();
    }
?>
~~~

Add a logout button to the clickme page.  When the user clicks on this button, they should be logged out and directed to the login page.

If a user is logged in and they go to the login page, their browser should be redirected to the clickme page without having to log in again.  The following code shows how to redirect the browser to clickme.php.

~~~
    // Redirect to the clickme page.
    header('Location: ./clickme.php'); 
~~~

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