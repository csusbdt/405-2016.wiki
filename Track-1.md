## Overview

There are two ways to build a Web page from database records: (1) incorporate information at server-side page generation time and (2) incorporate information on the client-side via Ajax retrieval.

In this assignment, you will create a Web page that displays the number of times the page has been retrieved from the server (called page views).  You should do this using technique 1 above (incorporate data during html page generation on the server).  In the next assignment, you will accomplish the same result using technique 2 (incorporate data via Ajax retrieval after the html has been loaded by the browser).

## Instructions

In your cse405 workspace, create a folder named _track1_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _track1_.  Use this database to store a page view counter.

Create a script in _index.php_ that makes a database connection using the PHP PDO facility.  When the script runs, increment the value of a page counter in the database and then insert this number into the HTML that gets returned to the browser.

Think about the race condition that exists when 2 clients access the script at the same time.  Two instances of the script will read the counter, increment it, then write the counter back into the database. If clients 1 and 2 both read the counter before writing it, then one of the increments will be lost.  For this reason, the following algorithm will sometimes lose page views.

    Select the counter column from page_views table.
    Increment the retrieved counter value.
    Update the counter column with the new counter value.

The following alternative process will not lose any views.

    UPDATE page_views SET counter = counter + 1;
    SELECT counter from page_views;

Make sure you use this or other technique to avoid losing page views.

Do error checking for all interactions with the PDO classes.  Catch and handle exceptions thrown by the PDO constructor and use the _A or exit("Error running A.")_ idiom when calling PDO functions.

Make sure that you have access to your browser's Javascript console while you are working on this and subsequent assignments because you will likely need to use it to debug errors.

## Video

* [Demonstration and discussion of this assignment, part 1](https://youtu.be/QIeplhjyAa4)
* [Demonstration and discussion of this assignment, part 2](https://youtu.be/AnW4B-YU3Ac)

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of track1 in the email.

## <s>Potential Exam Questions</s>

Note: there will be no exams in this course.

<s>Complete the missing code from the following implementation of index.php for the Track 1 assignment.
The missing code sections are designated with _INSERT CODE HERE_.</s>

~~~~
<?php
    // The database named track1 contains a table named page_views.  The page_views
    // table contains a single row and a single column named counter.  This counter value 
    // is incremented each time a browser requests the Web page.

    // Establish a database connection.
    try {
        $dbh = new PDO('mysql:host=localhost;dbname=track1', "root", NULL);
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


    // Extract the counter value from the row and store into a variable named _$counter_.
    INSERT CODE HERE


?>
<p>
Page Views: 
<?php 
    // Display the counter value to the user.
    print($counter) 
?>
</p>
~~~~

