## module.exports

* 'module' is a variable that represents the module, and 'exports' exposes the module as an object.


```javascript
let Book = {};
Book.JavaScript = "You Don't know JS";
module.exports = Book;
```


* module.exports can expose the current module as an object


```javascript
module.exports = {
    javascript: "You Don't know JS",
    getJavaScript: function(){
        return this.javascript;
    }
};
```



