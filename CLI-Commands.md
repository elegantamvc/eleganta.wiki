Eleganta can do everything you could possibly need to get your site up and running. Let's start from the begging and work our way through making our first site. 

##Basic Setup
Let's get started by instantiating our project. 

`-$ eleganta init myapp`

This command will automatically create a folder called `myapp` with the eleganta file structure in it. That's it! You've created your first eleganta app and are ready to run the server and see what it initially looks like. 

To run the server for your web app just enter the folder director and run `serve`

```
-$ cd myapp
-$ eleganta serve
```

##Productivity Commands
Okay, now that we know the basics, let's move on building things. Let's start by making a new model.

###Models
Just like our `init` command just specify the name of the new model you want and you'll be well on your way
```
-$ cd myapp
-$ eleganta make model foo
```

This command will make a new model file called `foo.js` in the `models` folder. This file will contains all the basics needed for setting up a model in Eleganta.

```Javascript
// myapp/app/models
const Model = require('eleganta').Model;

class Foo extends Model {
    constructor() {
        //Specify your properties here...
    }
}
```

###Controllers
You'll start to find that allot of the commands are very strait forward and have the same format.
```
-$ cd myapp
-$ eleganta make controller foo
```

This command will make a new controller file called `foo.js` in the `controllers` folder. This file will contains all the basics needed for setting up a controller in Eleganta.

```Javascript
// myapp/app/controllers
const Controller = require('eleganta').Controller;

class Foo extends Model {
    index() {
     //Your code here...
    }
}
```