ReactComponents use [Mocha](http://mochajs.org/) as the test framework.

To install Mocha:

    $ npm install -g mocha

This will make the `mocha` CLI globally available. 

AMD modules
---

Mocha tests have a `require` function built-in, meaning that your tests can use the `require` function without having to install any additional library. The problem is that it only works with CommonJS modules.

In order to work with AMD modules, install `amd-loader` locally in the ReactComponents folder

    npm install -g --save-dev amd-loader

Now, on the top of every test file, include the following line:

    require("amd-loader");

That will make the global `require` function work with both CommonJS and AMD modules.

Running Mocha tests
---

To test ReactComponents, go to the root directory and simply type `mocha`. Mocha will automatically search for a directory called `test` and run all tests inside it, recursively.

![](http://i.imgur.com/o1COiaK.png)

You can also run Mocha in `watch` mode, meaning that, it will automatically listen to file changes and re-run the tests as any file changes. In order to run in `watch` mode, type `mocha --watch`.

If you are using `WebStorm`, you can run Mocha from the console (alt + F12):

![](http://i.imgur.com/cE28tZv.png)
