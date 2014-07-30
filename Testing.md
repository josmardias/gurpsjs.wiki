This project use Jasmine framework to automated testing, through [Grunt][2] task runner.

To run the tests, follow this steps:

- Install grunt-cli (you will need [Npm][1]) for global access

``
$ sudo npm install -g grunt-cli
``

- Inside the cloned repo, install the required node modules

``
$ npm install
``

- Running jshint and tests

``
$ grunt dev
``

- Running only tests

``
$ grunt test
``

- Automatically rerun "dev" on file changes

``
$ grunt
``

[1]: https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
[2]: http://gruntjs.com/