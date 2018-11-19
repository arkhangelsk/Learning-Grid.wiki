## npm Command:

Run npm help to get a list of available commands.

## Common Issues:

**Issue:**

Error: Cannot find module '../lib/utils/unsupported.js'

**Solution:**

Uninstall node: $brew uninstall --force node

Install it again: $brew install node

If the above solution doesn't work, check out: https://gist.github.com/DanHerbert/9520689

OR run $brew uninstall --force node

then visit https://nodejs.org/en/ and download the LTS version and install, the error will be gone.

**Issue:**

npm throws error while trying to install any package globally without using sudo

**Solution:**

Check out: 

https://www.competa.com/blog/how-to-run-npm-without-sudo/

https://www.competa.com/blog/use-nvm-for-fun-and-profit-and-to-run-npm-without-sudo/