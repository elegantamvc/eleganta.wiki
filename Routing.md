Routing in Eleganta is actually very similar to how you go about it express.js. All routes will stem from the `routes.js` file located under `app/routes` by default. 

Let's take a look at a basic `routes.js` files

```Javascript
// app/routes/routes.js
const Route = require('eleganta').Route;

Route.get('/', 'MainController@index');
```

That's really all you need to start building routes in Eleganta. Pretty simple right? Let's dig in to how and why this works. 

The first part: `const Route = require('eleganta').Route;` just imports the value we need to start doing routing. 

After that we can make a series of method calls outlining how we want routing to work. 

The next part: `Route.get('/', 'MainController@index');` declares the type of route that we want to work with and how we want to handle that route. 

The method `get` that we call specifies the `HTTP` protocol we want the route to run over. 

The first string we pass to the method is the route of our website we want the action to take place on. In this instance it is set to `'/'` which is the root of the website. 

The second string we pass to the method defines the type of action we want to take place when some one reaches that route. The string is parsed as such `Controller@Method` by the `Route` class. The `Controller` half of the string points to a controller in the `controller` path and the second `Method` or `Action` value points to the specific `Method` of the controller we want to invoke. 