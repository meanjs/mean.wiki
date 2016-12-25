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

## Native Node Debugger

Update the server debug task to use native Node.js debugger


## Fixes

* nodemon / debug task is monitoring only some files, and not all project files. It's required to edit the assets and make sure all files such as the root server.js are being monitored for debugger.

