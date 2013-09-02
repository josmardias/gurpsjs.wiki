This project use Nodejs/Npm, Grunt and QUnit for automated testing.

To run the tests, follow this steps:

- Install grunt-cli (you will need [Npm][1])

``
$ sudo npm install -g grunt-cli
``

- Inside the cloned repo, install required npm's (we need devDependencies of package.json)

``
$ npm install
``

- Running jslint and tests

``
$ grunt
``

- To run tests

``
$ grunt test
``

- Automatically rerun on file changes

``
$ grunt watch
``

[1]: https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager