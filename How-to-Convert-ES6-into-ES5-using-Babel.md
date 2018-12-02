Use babel npm package to transpile your ES6 to ES5

1. Prerequisite: package.json
2. install babel required packages

```
npm install --save-dev @babel/core @babel/cli @babel/preset-env @babel/node
```

3. Create .babelrc file and copy below code into the file:


```
{
  "presets": ["@babel/preset-env"]
}
```

4. Create a npm build script using the babel command in package.json


```
"scripts": {
     "build": "babel src -d build"
``` 

The babel command takes two arguments: the path to your ES6 code and a path where you want your ES5 code to be placed.

Add the -d flag to the command to tell Babel to look for directories instead of files. In above example, ES6 code is in src directory and 'build' directory is to put ES5 code.

5. Run the npm command

```
npm run build
``` 

Now you'll see your converted JavaScript files in the build directory. 

Reference: 

[Convert ES6 into ES5 using Babel](https://medium.com/@SunnyB/how-to-convert-es6-into-es5-using-babel-1b533d31a169)

