I have just started to learn React, which is an open source Javascript library maintained by Facebook.  I created this page as a place to start taking notes on what I learn and ideas for assignments and test questions for CSE 405.

I installed PHP on my Macbook.  I created a file named _index.html_ and started a webserver instance using the following from the command line while in the same directory as index.html.

    php -S localhost:8000

This server is listening to port 8000, so I used [http://localhost:8000/](http://localhost:8000/) to access index.html.

These notes start from [the React project on Github](https://github.com/facebook/react).  I studied the README.md file and other sources and created the following code.

~~~~
<script src="https://fb.me/react-0.14.3.js"></script>
<script src="https://fb.me/react-dom-0.14.3.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
  
<div id="container" />

<script type="text/babel">
var HelloMessage = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

ReactDOM.render(
  <HelloMessage name="John" />,
  document.getElementById('container')
);
</script>
~~~~

I installed [React devtools](http://facebook.github.io/react/blog/2015/09/02/new-react-developer-tools.html) for Chrome.


 
