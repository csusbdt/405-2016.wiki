## Instructions

If you don't already have one, create a free account with [Codecademy](http://www.codecademy.com/).

Complete the [Codecademy PHP course](http://www.codecademy.com/tracks/php).

## Submission

After you complete the PHP course, email me a link to your Codecademy profile. For full credit on this assignment, your profile should show PHP as a completed skill.

The Codecademy lessons are known to have occasional mistakes.  If you suspect a mistake in a particular lesson, you can check the forum comments for discussion and resolution.

## Note

When you start writing PHP code, you may want to learn how to use the Cloud9 debugger, which allows you to step through running PHP code.  The video [Debugging PHP Code with Cloud9](https://www.youtube.com/watch?v=l5HxwCMTMz8) shows how to do this.  however, I haven't been able to get this to work yet.

When coming from a C++ background, I feel it is important to understand the scoping rules of PHP.  In particular, if you want a function to have access to a global variable, you need to declare that variable inside the function with the keyword _global_.  See [Variable scope](http://php.net/manual/en/language.variables.scope.php).  Also, some predefined global variables are considered _superglobals_, which means they can be accessed inside functions without declaring them as _global_ inside the function.  Examples of important superglobals include __$_SESSION__, __$_POST__ and __$_GET__.

