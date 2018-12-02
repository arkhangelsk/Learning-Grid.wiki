## module.exports

* 'module' is a variable that represents the module, and 'exports' exposes the module as an object.


```javascript
let Book = {};
Book.JavaScript = "You Don't know JS";
module.exports = Book;
```


* module.exports can expose the current module as an object. You can do this by wrapping any collection of data and functions in an object, and exporting the object using module.exports


```javascript
module.exports = {
    javascript: "You Don't know JS",
    getJavaScript: function(){
        return this.javascript;
    }
};
```

## export default

When using ES6 syntax, use export default in place of module.exports statement to export JavaScript objects, functions, and primitive data types.


```javascript
let Car = {};

export default Car;
```

## import

In ES6 syntax, module introduces the import keyword for importing objects.


```javascript
import Car from './car';
```

In the above example Car specifies the name of the variable to store the default export in. If you are working with local files, no extension is required with the name of the file.

## Named Exports

In ES6, we can also use named exports that allow exporting data through the use of variables.


```javascript
let colors = '';

function isWhite() {
}; 
function isBlack() {
}; 

export { colors, isWhite, isBlack};
```

Named exports can also be exported by placing the keyword export in the beginning of the variable declaration statement.


```javascript
export let colors = '';

export function isWhite() {
}; 
function isBlack() {
}; 
```

## Named Imports


```javascript
import { isWhite, isBlack } from './colors';

console.log(isWhite);
```