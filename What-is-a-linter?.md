* A linter performs static analysis on code.
* Linter scans code to look for wrong usages such as syntax errors and coding convention violations. 
* Linters can be configured with specific rules, which look for violations of specific coding conventions.
* Linters allow ignoring the rules for selected lines and files.

## Popular JS Linter:

### ESLint:
**Install ESLint:** 
```
npm install -g eslint
```

**Configure ESLint:**
The config file allows defining what features and rules we want to use. There are three formats of config files supported by ESLint i.e. JavaScript, JSON, YAML. The name of the config file is `.eslintrc.*`

Create a config file by running below command:

```
eslint --init
```
After you provide answers to a few questions, a file will be created in the root folder named `.eslintrc.*` The file type depends on your chosen file format.

**Sample File:**
```
module.exports = {
  "parserOptions": {
    "ecmaVersion": "6",
    "sourceType": "module"
  },
  "env": {
    "node": true,
    "es6": true
  },
  "rules": {
    "no-empty": "error",
    "no-multiple-empty-lines": "warn",
    "no-var": "error",
    "prefer-const": "error"
  }
};

```



