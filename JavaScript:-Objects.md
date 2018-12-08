## Getters:

```
const employee = {
  _name: 'Ambreen',
  _yearOfExp: 20,
  _dept: 'CS',
  get yearOfExp(){
    
    if((typeof this._yearOfExp) === 'number'){
      return `employee current year of experience is ${this._yearOfExp}`;
    } else {
      return 'Error: cannot retrieve value';
    }
  }
};

console.log(employee.yearOfExp);

```

**output:**
```
"employee current year of experience is 20"
```