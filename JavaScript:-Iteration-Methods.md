Built-in JavaScript methods that help to iterate through an array are called iteration methods or iterators. Let's have a look at the different type of iterators:

1. forEach
2. map
3. filter
4. find
5. every
6. some
7. reduce

## 1. forEach
* .forEach() takes an argument of callback function.
* .forEach() will loop through the array and execute the callback function for each element of the array. 
* During each iteration, the current element will be passed as an argument to the callback function.
* The callback function can be in function declaration format, function expression or an arrow function.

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

## 2. map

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