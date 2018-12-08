Built-in JavaScript methods that help to iterate through an array are called iteration methods or iterators. Let's have a look at the different type of iterators:

1. forEach
2. map
3. filter
4. find
5. every
6. some
7. reduce

## 1. The .forEach() method:
* .forEach() takes an argument of callback function.
* .forEach() will loop through the array and execute the callback function for each element of the array. 
* During each iteration, the current element will be passed as an argument to the callback function.
* The callback function can be in function declaration format, function expression or an arrow function.
* The return value for .forEach() will be undefined.

```javascript
const boxes = [
    { height: 10, width: 30 },
    { height: 20, width: 50 },
    { height: 30, width: 60 }
  ];
  let areas = [];
  
  boxes.forEach(function(box){
      areas.push(box.height*box.width);
  });

console.log(areas);
```
**output:**
```
[ 300, 1000, 1800 ]
```

## 2. The .map() method:
* when we call .map() on an array, it takes an argument of a callback function and returns a new array.

```javascript
let students = [{id: 1, name: 'Tim', course: 'Java'}, 
                {id: 2, name: 'James', course: 'JavaScript'}, 
                {id: 3, name: 'David', course: 'Python'}];

//directly getting a property value from array using map
let name = students.map(function(student){
    return student['name'];
});    

function pluck(array, property){
    let a2 = array.map(function(obj){
        return obj[property];
    });
    return a2;
}

console.log(name);

//getting desired peroperty values using a function
console.log(pluck(students, 'id'));
console.log(pluck(students, 'name'));
console.log(pluck(students, 'course'));

```
**output:**
```
[ 'Tim', 'James', 'David' ]
[ 1, 2, 3 ]
[ 'Tim', 'James', 'David' ]
[ 'Java', 'JavaScript', 'Python' ]
```

## The .filter() method:
* The .filter() method returns a new array after filtering out certain elements from the original array.
* The callback function for the .filter() method returns either true or false depending on the element that is passed to it. 
* The elements for which the callback function returns true as value is added to the new array.

```javascript
let employees = [{id: 1, name: 'James', dept: 'IT'},
                {id: 2, name: 'David', dept: 'Accounts'},
                {id: 3, name: 'Tim', dept: 'HR'}, 
                {id: 4, name: 'Vinod', dept: 'IT'}];

const deptCS_Filter = employees.filter(function(employee){
   return employee.dept === 'IT';
});

console.log(deptCS_Filter);
```
**output:**
```
[ { id: 1, name: 'James', dept: 'IT' },
{ id: 4, name: 'Vinod', dept: 'IT' } ]
```