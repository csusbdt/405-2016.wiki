## Overview

There are two ways to build a Web page from database records: (1) incorporate information at server-side page generation time and (2) incorporate information on the client-side via Ajax retrieval when the Web page is loaded.  

Like the previous assignment, you will create a Web page that displays the number of times the page has been retrieved from the server (called page views).  However, unlike the previous assignment, retrieve the page view counter using Ajax and incorporate it into the Web page when the page loads.

## Instructions

In your cse405 workspace, create a folder named _track2_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _track2_.  Use this database to store a page view counter.

Create a file _index.html_ that contains the HTML the browser retrieves form the server.  Create a script in _page_views.php_ that makes a database connection using the PHP PDO facility.  When the script runs, increment the value of a page counter in the database and then return the number to the Javascript running in the browser.

Format the response from the server so that it is a JSON object.  Use the browser's _JSON.parse_ function to parse the response into a Javascript object.

For the AJAX request, use the browser's _XMLHttpRequest_ constructor to communicate with the PHP running on the server side.  Do not use a library such as jQuery to do the AJAX request.

## Video

[Demonstration and discussion of this assignment](https://youtu.be/3EfaUcfKLfY)

## Submission

Send me an email with a link to your Cloud9 workspace. Include your name and subject line of track2 in the email.
