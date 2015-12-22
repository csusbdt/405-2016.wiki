## Instructions

In your cse405 workspace, create a folder named _login_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _login_.  Use this database to store button clicks as described below.  All access with the database should be done using PHP PDO facilities.

Create a login page.  When the user logs in, they go to the clickme page described next.

Create a Web page that has a button that says "Click me."  Track the number of times the logged in user clicks the button.  Track the number of clicks separately for each user.  Maintain these numbers in the database. 

Require the user to login to access the clickme page.  If a user tries to access the clickme page directly, they should be redirected to the login page.

Add a logout button to the clickme page.  When the user clicks on this button, they should be logged out and directed to the login page.

If a user is logged in, if they go to the login page, they should be directed directly to the clickme page without having to log in again.

## Video

* [Demonstration and discussion of the login assignment, part 1](https://youtu.be/F2aGHpfTTl4)
* [Demonstration and discussion of the login assignment, part 2](https://youtu.be/dZVlwo4Pwng)
* [Demonstration and discussion of the login assignment, part 3](https://youtu.be/ihll2SUWLoU)

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of _login_ in the email.

## Exam Questions

* What aspect of HTTP does PHP use to implement sessions?
* What is the name of the variable that PHP provides to scripts to read and write session data?
* Provide an example of code that reads session data.
* Provide an example of code that writes session data.
* How do we implement login using sessions?
* Provide code that determines the user is not logged in and redirects the user to the login page.
* What is the name of the header that the browser sends to the server that is used by PHP to maintain sessions?
* What is the name of the header that the server returns to the browser that is used by PHP to maintain sessions?
* Provide code for logout.php, which logs out the user.
* Assume you have access to a function __check_valid(username, password)__, which returns true if the username and password are valid and false otherwise.  Provide code for login.php, which logs in the user.
* Provide code for index.php, which gets a username and password from the user and submits them to login.php.

Add the code missing from the following login script.

~~~~
<?php

    session_start();

    // Extract the submitted username and password.
    $username = $_POST['username'];
    $submitted_password = $_POST['password'];

    // Check for invalid data.
    if (!isset($username) or !isset($submitted_password)) {
        header('Location: ./'); 
        INSERT MISSING LINE OF CODE HERE


    }

    // Connect to the database.
    try {
        $dbh = new PDO("mysql:host=localhost;dbname=login", "root", NULL);
    } catch (PDOException $e) {
        exit('Database connection failed: ' . $e->getMessage());
    }

    // Retrieve the actual password for the given user.
    $stmt = $dbh->prepare("SELECT password FROM users WHERE username = :username");
    INSERT MISSING CODE HERE




    // If there is no such user, then redirect to login page.
    if ($stmt->rowCount() == 0) {
        header('Location: ./');
        INSERT MISSING LINE OF CODE HERE


    }

    // Extract the actual password.
    $row = $stmt->fetch() or exit("fetch failed.");
    $actual_password = $row["password"];

    // If the submitted password does not match the actual password, 
    // then redirect to login page.
    if ($submitted_password != $actual_password) {
        header('Location: ./'); 
        INSERT MISSING LINE OF CODE HERE


    }
	
    // Log the user in.
    INSERT MISSING CODE HERE


 
    // Redirect to the clickme page.
    header('Location: ./clickme.php'); 
?>
~~~~
