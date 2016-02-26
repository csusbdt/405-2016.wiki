## Overview

There are two ways to build a Web page from database records: (1) incorporate information at server-side page generation time and (2) incorporate information on the client-side via Ajax retrieval when the Web page is loaded.  

Like the previous assignment, you will create a Web page that displays the number of times the page has been retrieved from the server (called page views).  However, unlike the previous assignment, retrieve the page view counter using Ajax and incorporate it into the Web page when the page loads.

## Instructions

In your cse405 workspace, create a folder named _track2_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _track2_.  Use this database to store a page view counter.

Create a file _index.html_ that contains the HTML the browser retrieves form the server.  Create a script in _page_views.php_ that makes a database connection using the PHP PDO facility.  When the script runs, increment the value of a page counter in the database and then return the number to the Javascript running in the browser.

Format the response from the server so that it is a JSON object.  One way to do this is as follows.  Assume that the variable __$counter__ contains the page view count of 39.

~~~
$responseObject = array(counter => $counter);
$json = json_encode($responseObject);
print($json);
~~~

The expression <code>array(counter => $counter)</code> constructs an associative array with a single key named "counter" associate with the value _39_, assuming for this example that the page count is 39.  We can also refer to this associative array as an _object_; they are similar to objects in Javascript.

The expression <code>json_encode($responseObject)</code> generates the string _{ "counter": 39 }_.  This string is the JSON representation of the object referred to by <code>$responseObject</code>.

The expression <code>print($json)</code> writes the json string into the body of the HTTP response message to be returned to the browser.

For the AJAX request, use the browser's _XMLHttpRequest_ constructor to communicate with the PHP running on the server side.  Do not use a library such as jQuery to do the AJAX request.  The following code can be used through out the remainder of the course for all ajax requests.

~~~
// The following ajax function assumes that all data sent and received is in
// the form of a json encoded object sent using an http POST.
function ajax(url, requestObject, responseHandler) {
    var httpRequest = new XMLHttpRequest();
    if (!httpRequest) {
        alert('Browser not supported.');
        return;
    }
    httpRequest.onreadystatechange = function() {
        var responseObject;
        if (httpRequest.readyState === XMLHttpRequest.DONE) {
            if (httpRequest.status === 200) {
                try {
                    responseObject = JSON.parse(httpRequest.responseText);
                } catch(e) {
                    responseHandler({ 
                        result: 'error', 
                        msg: 'JSON.parse exception.\n' + httpRequest.responseText
                    });
                }
                responseHandler(responseObject);
            } else {
                responseHandler({ result: 'error', msg: 'There was a problem with the request.'});
            }
        }
    };
    httpRequest.open('POST', url);
    httpRequest.setRequestHeader("Content-type", "application/json");
    httpRequest.send(JSON.stringify(requestObject));
}
~~~

You can place this code into a file named _ajax.js_ and include it in your html file with the following.

~~~
<script src="ajax.js"></script>
~~~

Use the browser's _JSON.parse_ function to parse the response into a Javascript object.

## Video

[Demonstration and discussion of this assignment](https://youtu.be/3EfaUcfKLfY)

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of track2 in the email.

## <s>Potential Exam Questions</s>

Note: there will be no exams in this course.

<s>Consider the following code for _index.html_, which was used to solve the Track2 assignment.</s>

~~~~
<p>
Page Views: <span id="page_views"></span>
</p>

<script>
(function() {
    var httpRequest = new XMLHttpRequest();
    if (!httpRequest) {
        alert('Browser not supported.');
        return;
    }
    httpRequest.onreadystatechange = function() {
        if (httpRequest.readyState === XMLHttpRequest.DONE) {
            if (httpRequest.status === 200) {
                try {
                    var response = JSON.parse(httpRequest.responseText);
                } catch(e) {
                    alert('JSON.parse exception.');
                }
                document.getElementById('page_views').innerHTML = response.counter;
            } else {
                alert('There was a problem with the request.');
                return;
            }
        }
    };
    httpRequest.open('POST', 'http://cse405-csusbdt.c9users.io/track2/page_views.php');
    httpRequest.send();
})();
</script>
~~~~

<s>Complete the missing code from the following implementation of _page_views.php_ for the Track 2 assignment.
The missing code sections are designated with _INSERT CODE HERE_.</s>

~~~~
<?php
    // The database named track2 contains a table named page_views.  The page_views
    // table contains a single row and a single column named counter.  This counter value 
    // is incremented each time a browser requests the Web page.

    // Establish a database connection.
    try {
        $dbh = new PDO('mysql:host=localhost;dbname=track2', "root", NULL);
    } catch (PDOException $e) {
        exit('Database connection failed: ' . $e->getMessage());
    }

    // Create a prepared statement to increment the number of page views.
    INSERT CODE HERE



    // Execute the prepared statement.  On failure, print "UPDATE failed" and 
    // terminate further execution of the script.
    $stmt->execute() or exit("UPDATE failed.");
    INSERT CODE HERE



    // Create a prepared statement to read the number of page views.
    INSERT CODE HERE



    // Execute the prepared statement.  On failure, print "SELECT failed" and 
    // terminate further execution of the script.
    INSERT CODE HERE


    // Fetch the first row of the result set.  On failure, print "Fetch failed" and
    // terminate further execution of the script.
    INSERT CODE HERE


    // Extract the counter value from the row and store into a variable named $counter.
    INSERT CODE HERE




    // Return the page views counter to the browser using JSON.
    INSERT CODE HERE




?>
~~~~