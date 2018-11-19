## Check Node Installation & install Path:

**Install Node:**

> $brew install node

**Upgrade Node Version:**

> $brew upgrade node

**Check Node/npm/npx version:**

> $node -v

> $npm -v

> $npx -v

**Check Node/npm/npx installation path:**

> $which node 

> $which npm

> $which npx

## REPL:

**Open Node REPL:**

> $node

**Open multi-line editor in REPL:**

> $.editor

**Check commands available in REPL:**

> $.help

## Check if your version of node supports modern JavaScript:
Start node in REPL mode and type below line of code in node interactive session. If you get an error, means you need to upgrade your node version:

**Modern JS Test:**

> (async (a = 1, ...b) => ({ ...b, a, [a]: `${a}` }))()

**New Promise APIs:**

> util.promisify

> require('fs').promises

Ref: https://gist.github.com/samerbuna/8d9d36576df425181e70e50b3cb35f3a

## Timer Commands:

https://nodejs.org/en/docs/guides/timers-in-node/

## Node CLI

https://nodejs.org/api/cli.html

**Examples:**

> node -p "os.cpus().length"

> $node -p "process.versions.v8"

Check the full list of available options by using below command:

> $node -h | less

## Process Object - Node built-in bridge to the O/S

https://nodejs.org/api/process.html

**Examples:**

> $process.env.USER 

Note: Process environment value can be passed through command line or by exporting as environment variable.

## Resources:

https://github.com/jscomplete/ngs

