I have just started to learn React, which is an open source Javascript library maintained by Facebook.  I created this page as a place to start taking notes on what I learn and ideas for assignments and test questions for CSE 405.

I installed PHP on my Macbook.  I created a file named _index.html_ and started a webserver instance using the following from the command line while in the same directory as index.html.

    php -S localhost:8000

This server is listening to port 8000, so I used [http://localhost:8000/](http://localhost:8000/) to access index.html.

I studied the README.md file from [the React project on Github](https://github.com/facebook/react) and other sources and created the following code.  I placed this in _index.html_ and reloaded my browser window to see the changes.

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

While viewing index.html, I opened the Dev Tools window.  I noticed a _React_ tab, which I selected.  In the rightmost panel, I noticed the line that said _$r in the console window_, so I submitted the following in the console window to see what would happen.

    console.log($r);

This displayed the constructor used to create the React class _HelloMessage_, which my code defines. 

I added the name _window_ to the watch panel and expanded it to see the names in the global namespace.  I noticed two names that were in boldface font: __React__ and __ReactDOM__.  I assume that the React library added these.

I started reading through the [Top-Level API](https://facebook.github.io/react/docs/top-level-api.html) in the Reference section of the React documentation.

 
