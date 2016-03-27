## Introduction

In this course, you will create a single Cloud9 workspace named _cse405_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating a workspace and sharing it with the teaching assistant and me.

## Instructions

1. Unless you already have one, create a free [Cloud9](http://c9.io/) account.
2. Create a Cloud9 workspace named __cse405__ using either the Custom or PHP project type.  You will do all your work in this workspace for the remainder of the course.  _If you create a Custom project type, see the notes at the bottom of this Web page._
3. Create a file named _index.html_ to serve as the home page for your site.  Include the following list in this file.
<pre>
&lt;h2>CSE 405 Assignments&lt;/h2>
&lt;ul>
&nbsp;&nbsp;&lt;li>&lt;a href="track1/">track1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="track2/">track2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="login/">login&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="blog1/">blog1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="blog2/">blog2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="react/">react&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="project/">project&lt;/a>
&lt;/ul>
</pre>
This Web page file should be located directly the root folder of your cse405 workspace. The links within the web page point to folders that contain work from subsequent assignments.  
4. Share your workspace with Mark Swoope and me, so that we can evaluate your work through out the course.  Mark's Cloud9 id is _markswoope_ and my id is _csusbdt_. Make sure you give us read-write privileges to your workspace.

## Video

[Discussion of this assignment](https://youtu.be/iudg_ji9iwk)

## Submission

Send teaching assistant Mark Swoope an email with your name and a link to your workspace.  His email address is markswoope0@gmail.com.  Write _cloud9_ in the subject line of the email.

## Apache2

It's possible to control the Cloud9 Apache Web in your workspace from the terminal window.  For example, the following command starts the server.

    apache2 -k start

Run `apache2 -h` to see more options.

If you use this approach to start and stop apache2 server, then you may need to issue the following command to discover the URL of your running site.

    echo $C9_HOSTNAME

I learned how to do this by studying the configuration files under the following folder.

    /etc/apache2/

You might want to become familiar with these files to learn more about how to control the Apache Web server.

## Unix Screen Utility

Because I like to use the Unix screen utility when I work, I installed it with the following command.

    sudo apt-get install screen

Then I created _~/.screenrc_ with the following contents to skip screen's intro message.

    startup_message off

Here are the screen commands I use:

command        | description
---------------|-------------
screen         | Type in _screen_ in the console to start a screen session.
exit           | Exit a screen instance.  When you exit all screen instances, the screen program exits and your screen session is over. You should always cleanly exit all your screen instances when you want to stop working unless you want to keep a session going to resume later.
CTR-A <br> C   | Create a screen instance.
CTR-A spacebar | Switch to next screen instance.
screen -d      | Detach a screen session.
screen -r      | Resume a detached screen session.
screen -dr     | Detach and resume a screen session. This is needed in case you didn't exit a screen session cleanly.
