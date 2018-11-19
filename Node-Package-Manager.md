## npm Command:

Run npm help to get a list of available commands.

## Package.JSON

Run the command **npm init** to create the file while answering some questions about your project.

Run the command **npm init -y** to create the file with default values without a need to answer any question.

This file:

* Contains meta-data about your project
* Manages dependencies of your project
* Contains scripts that help in generating builds, running tests and some other stuff

Run the command **npm install** to install dependencies from an existing project using Package.JSON

**Adding dependencies to Package.JSON**

> npm install packagename --save //install as devDependency

> npm install -D packagename //install as dependency

> npm help install //to check help for npm install command

## Package-lock.JSON

* Automatically generated for any operations where npm modifies either the node_modules tree, or package.json.
* As the package-lock specifies a version, location and integrity hash for every module and each of its dependencies, the install it creates will be the same, every single time. 

**References:**

https://medium.com/beginners-guide-to-mobile-web-development/why-package-json-npm-basics-cab3e8cd150

https://medium.com/coinmonks/everything-you-wanted-to-know-about-package-lock-json-b81911aa8ab8

## Semantic Versioning (SemVer)

Major.Minor.Patch (4.5.0)

* Major: Breaking Changes
* Minor: Backward Compatible
* Patch: Bug Fixes 

## Common Issues:

**Issue:**

Error: Cannot find module '../lib/utils/unsupported.js'

**Solution:**

Uninstall node: $brew uninstall --force node

Install it again: $brew install node

If the above solution doesn't work, check out: https://gist.github.com/DanHerbert/9520689

OR run $brew uninstall --force node

then visit https://nodejs.org/en/ and download the LTS version and install and the error will be gone.

**Issue:**

npm throws error while trying to install any package globally without using sudo

**Solution:**

Check out: 

https://www.competa.com/blog/how-to-run-npm-without-sudo/

https://www.competa.com/blog/use-nvm-for-fun-and-profit-and-to-run-npm-without-sudo/