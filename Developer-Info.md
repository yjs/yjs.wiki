The following code conventions apply to all the repositories in the y-js organization.

## Code style
[![js-standard-style](https://cdn.rawgit.com/feross/standard/master/badge.svg)](https://github.com/feross/standard)

Two ways to lint your code:
* The easy way: `npm run-script lint`
* The hard way:
  * Install standard, and babel parser globally: `npm install -g standard babel-eslint`
  * Run `standard`


## Gulp tasks
Every y-* project provides the following gulp tasks:

Name          | Description              
--------------|-----------------------------  
build:dist    | Builds the files in the dist repository
build:test    | Build test files (in ./build/)
dev:node      | Watch files and run tests with nodejs
dev:browser   | Watch files and run tests in the browser
dev:examples  | Watch files, build:dist, copy:dist and serve ./dist/
test          | Test project with nodejs
deploy        | Build, increase semver tag, commit, and tag ./dist/
copy:dist     | Copy ./dist files to ./dist/Examples/bower_components/y-*/


## Contribution
We never work on the master branch. You create a pull request if you are sure that the code works. Then it is reviewed by other contributors, before it is merged into the master branch.

