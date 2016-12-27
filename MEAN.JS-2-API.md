# Packages

Changes made to packages from the original MEAN.JS 1

## Removed
* `node-inspector` not compatible with Node v7 and not required due to new V8 `debug` parameter support
* `phantomjs-prebuilt` not required for backend
* `wiredep` and the plethora of libraries related to frontend design, i.e: `gulp-angular-templatecache`, `gulp-csslint`, etc.

## Added
* `sequelize` library for SQL-based ORM
* `mysql` library as the default SQL engine for the sequelize ORM

# TODO

## Lint update

Remove all the customized eslint config and choose one standard to work with.

## Commitizen

Add config for easy git commits workflow and standards
Reference: https://github.com/commitizen/cz-cli

* @todo add commitizen as a local devDependency package and use it via npm run-script to commit

## Native Node Debugger

* Update the server debug task to use native Node.js debugger
* Use Node.js DEBUG for app debugging

## Introduce global HTTP statuses

Make use of [node-http-status](https://github.com/wdavidw/node-http-status) library to use standard enums-based status codes.

## Error handler

Generalize the error handler through-out the APIs

## Dynamic expressjs middlewares

Provide the option for anyone to configure and set middlewares through modules (just like we do with routes and the config/ folder)

## Base API URL

Right now all API routes are declared through manual URLs such as:

```
app.route('/api/users/me').get(users.me);
```

The `/api` prefix should be a configurable global instead of manually typed for routes.

## API Versioning

Support an API versioning scheme, whether through the URLs (i.e: /api/v1/) or other mechanisms (i.e: header or parameters).

## Tests

Revamp and refactor all tests:

* throw mocha, shouldjs and istanbul out
* bring in ava and nyc
* rename all test files from *.tests.js to *.test.js which is more common to glob
* @todo seek out alternative for supertest
* @todo currently all tests show up under `tests/*`, consider separating them to their types, such as `test/unit`, `test/integration` etc

## SequelizeJS

* enable proper seed database support
* enable support to force the database seed (called sync) which drops all tables and re-creates
* enable debugging support. currently sequelizejs spits out queries to the console (shows up on app console and when running tests)

## Fixes

* nodemon / debug task is monitoring only some files, and not all project files. It's required to edit the assets and make sure all files such as the root server.js are being monitored for debugger.


