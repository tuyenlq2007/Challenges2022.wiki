lambda expressions
#javascript 

//lamda A lambda expression is a short block of code which takes in parameters and returns a value
var anon = (a, b) => { return a + b };
console.log (anon(1,2)) 

let x=[1,2,3,4].filter(function (value) {return value % 2 === 0});
console.log (x) //2,4 

//Higher-Order Functions 
const arr1 = [1, 2, 3]; 
const arr2 = arr1.map(function(item) { return item * 2; });
console.log(arr2); 

