## Overview

The purpose of this assignment is to learn how to use the Javascript library developed by Facebook called [React](https://facebook.github.io/react/index.html).  

Libraries such as React, Angular and Ember are helping to push user interface code away from the server and to the client.  They are being used more frequently in industry and may end up being an important skill for students to develop when they strike out looking for their first job.  The article [JavaScript Frameworks: The Best 10 for Modern Web Apps](http://noeticforce.com/best-Javascript-frameworks-for-single-page-modern-web-applications) presents an interesting overview of the state of Javascript libraries at this point in time.  You might want to glance at that article.  In any case, you might want to dig into the [React Documentation](https://facebook.github.io/react/docs/) to get a better understanding of this assignment.

In this assignment, you will convert your solution to the [[Login]] assignment into one that uses React and follows the coding patterns described in the React documentation.

## Instructions

Do your work for this assignment in a folder named _react_ in your Cloud9 workspace.

Create a database named _react_ for this assignment. All access with the database should be done using PHP PDO facilities.

Interaction between React components and PHP script should be done be sending and receiving data in the form of JSON strings. Either develop your own ajax function for this purpose that relies directly on the XMLHttpRequest constructor that is built into the browser or use the ajax code provided to you in the [[Track-2]] assignment.



## Hints

You can use the following SQL to create a table named _comments_.

~~~
CREATE TABLE comments (
    id int primary key auto_increment,
    author varchar(255),
    text text
);
INSERT INTO comments (author, text) VALUES ('Alice', 'Hello Bob.');
INSERT INTO comments (author, text) VALUES ('Bob', 'Hello *Alice*.');
~~~

You can use the following to retrieve the comments from the database and return the result to the browser.

~~~
<?php
    try {
        $dbh = new PDO("mysql:host=localhost;dbname=react", DB_USER, DB_PASSWORD);
        $dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
        $stmt = $dbh->prepare("SELECT * from comments");
        $stmt->execute();
        $comments = $stmt->fetchAll();
    } catch (PDOException $e) {
        $response = array('result' => 'error', 'msg' => $e->getMessage());
        print(json_encode($response));
        exit();
    }
    $response = array( 'result' => 'success', 'comments' => $comments );
    print(json_encode($response));
?>
~~~

The following code shows how to retrieve the data from comments.php using the ajax function provided in the [[Track-2]] assignment.  The code changes the state of the component to refer to the retrieved comments.

~~~
ajax(this.props.url, null, function(response) {
    if (response.result === 'error') {
        console.log(response.msg);
    } else {
        this.setState({data: response.comments});
    }
}.bind(this));
~~~

You can use the following code to add a new comment to the database.

~~~
<?php
$comment = json_decode(file_get_contents("php://input"), true);
$author = $comment['author'];
$text   = $comment['text'];
	
try {
    $dbh = new PDO("mysql:host=localhost;dbname=react", DB_USER, DB_PASSWORD);
    $dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $stmt = $dbh->prepare("INSERT INTO comments (author, text) values (:author, :text)");
    $stmt->bindParam(':author', $author, PDO::PARAM_STR);
    $stmt->bindParam(':text', $text, PDO::PARAM_STR);
    $stmt->execute();
    $stmt = $dbh->prepare("SELECT * from comments");
    $stmt->execute();
    $comments = $stmt->fetchAll(PDO::FETCH_OBJ);
    } catch (PDOException $e) {
        $response = array('result' => 'error', 'msg' => $e->getMessage());
        print(json_encode($response));
        exit();
    }
    $response = array( 'result' => 'success', 'comments' => $comments );
    print(json_encode($response));
?>
~~~

## Video

Here are the videos I recorded while working on this assignment.  These videos are optional -- it's possible and good for you to do the research on your own.  I am new to React and also not an expert on PHP so these videos show you how I do research and solve problems.  

* [video 1](https://youtu.be/RcrYyP5-t6Y)
* [video 2](https://www.youtube.com/watch?v=L6zjM_njJxg)
* [video 3](https://youtu.be/R2DgK9Z1pEM)
* [video 4](https://youtu.be/ZgwJsHSNBQo) 

## Submission

To complete this assignment, email me a link to your Cloud9 workspace.  Your code should run correctly.  Include your name and subject line of _react_ in the email.

## Notes

* My [[React Notes]]
