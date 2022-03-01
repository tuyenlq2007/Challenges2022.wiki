Functions Assigned to Variables
In JavaScript, functions are a data type just as strings, numbers, and arrays are data types. Therefore, functions can be assigned as values to variables, but are different from all other data types because they can be invoked.

Callback Functions
In JavaScript, a callback function is a function that is passed into another function as an argument. This function can then be invoked during the execution of that higher order function (that it is an argument of).

Since, in JavaScript, functions are objects, functions can be passed as arguments.

lambda expressions
#javascript 

//lamda A lambda expression is a short block of code which takes in parameters and returns a value
var anon = (a, b) => { return a + b };
console.log (anon(1,2)) 

let x=[1,2,3,4].filter(function (value) {return value % 2 === 0});
console.log (x) //2,4 

//Higher-Order Functions 
Higher-Order Functions
In Javascript, functions can be assigned to variables in the same way that strings or arrays can. They can be passed into other functions as parameters or returned from them as well.

A “higher-order function” is a function that accepts functions as parameters and/or returns a function

const arr1 = [1, 2, 3]; 
const arr2 = arr1.map(function(item) { return item * 2; });
console.log(arr2); 

