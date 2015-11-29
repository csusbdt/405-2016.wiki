## Introduction

In this course, you will create a single Cloud9 workspace named _cse405_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating a workspace and sharing it with me.

## Instructions

1. Unless you already have one, create a free [Cloud9](http://c9.io/) account.
2. Create a Cloud9 workspace named __cse405__ using the PHP project type.  You will do all your work in this workspace for the remainder of the course.
3. Create a file named _index.html_ to serve as the home page for your site.  Include the following list in this file.
<pre>
&lt;h2>CSE 405 Assignments&lt;/h2>
&lt;ul>
&nbsp;&nbsp;&lt;li>&lt;a href="track1/">track1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="track2/">track2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="login/">login&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="blog1/">blog1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="blog2/">blog2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="react1/">react1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="react2/">react2&lt;/a>
&lt;/ul>
</pre>
These links point to folders that contain work from subsequent assignments.
4. Share your workspace with me, so that I can evaluate your work through out the course.  My Cloud9 id is _csusbdt_. Make sure you give me read-write privileges.

## Submission

Send me an email with your name and a link to your workspace.  Write _cloud9_ in the subject line of the email.

## Issue

You might get the following error message when trying to run Apache.

    sed: can't read /etc/php5/apache2/conf.d/20-xdebug.ini: No such file or directory
    Process exited with code: 2

If you do get this message, then open the URL that is displayed above the error message and then open a terminal window and run the following command:

    apache2 -k start

Now refresh the the page you opened for the displayed URL.
