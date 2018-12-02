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



