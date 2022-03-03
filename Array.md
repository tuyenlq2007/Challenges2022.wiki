**insertion sort**
#javascript 

`
const insertionsort = (nums) => {
  for (let i = 1; i < nums.length; i++) {
    let j = i - 1
    let position = nums[i]
    while (j >= 0 && nums[j] > position) {
      //move larger number to right
      nums[j+1]=nums[j]
      j--
    }
    nums[j+1] = position
  }
  return nums
} 

console.log(insertionsort([3,4,2,17]));
`
**Sort an array of strings alphabetically**

`
const insertionsort = (strs) => {
  for (let i = 1; i < strs.length; i++) {
    let j = i - 1
    let pos = strs[i]
    while (j >= 0 && strs[j].localeCompare(pos)>0) {
      //move larger number to right
      strs[j+1]=strs[j]
      j--
    }
    strs[j+1] = pos
  }
  return strs
}
console.log(insertionsort(['z','a','b','c']));
`


**Get nth element of array**
**Get last n elements of an array**

**Array Method .reduce()**
The .reduce() method iterates through an array and returns a single value.

It takes a callback function with two parameters (accumulator, currentValue) as arguments. On each iteration, accumulator is the value returned by the last iteration, and the currentValue is the current element. Optionally, a second argument can be passed which acts as the initial value of the accumulator.


**Array Method .forEach()**
The .forEach() method executes a callback function on each of the elements in an array in order.

`
const copyItems = [];
[1,2,3].forEach(element=>copyItems.push(element/2));
console.log(copyItems);
`


**Array Method .filter()**
The .filter() method executes a callback function on each element in an array. The callback function for each of the elements must return either true or false. The returned array is a new array with any elements for which the callback function returns true.
`
console.log([1,2,3].filter(element => element > 2));
console.log([1,2,3].filter(function(element){return element > 2 }));
`

**Array Method .map()**
The .map() method executes a callback function on each element in an array. It returns a new array made up of the return values from the callback function.

The original array does not get altered, and the returned array may contain different elements than the original array.

`
const copyItems = [];
[1,2,3].map(element => copyItems.push(element))
console.log(copyItems);

`

**Array to string**
var me=''; 
['1','2','3'].forEach(element=>me=me+element); 
console.log(me);

**Write a JavaScript program to find the most frequent item of an array. Go to the editor
Sample array : var arr1=[3, 'a', 'a', 'a', 2, 3, 'a', 3, 'a', 2, 4, 9, 3];
Sample Output : a ( 5 times )**

var a=[3, 'a', 'a', 'a', 2, 3, 'a', 3, 'a', 2, 4, 9, 3]
var max=0;
var most;
for (let i=0;i<a.length;i++){
    let count=1;
    for (let j=i+1; j<a.length;j++){
        if (a[j]==a[i]){
            count++;
            a[j]='';
        }
    }
    if (a[i]!=''){
        if (count>max) {max=count; most=a[i];}
    }
}
console.log (most);
console.log (max);



**Write a JavaScript program which accept a number as input and insert dashes (-) between each two even numbers. For example if you accept 025468 the output should be 0-254-6-8.**
const number = 1025468;
const arrayOfNumber = number.toString().split('');
var stringOfa='';
arrayOfNumber.forEach(num=>num%2===0 ? stringOfa=stringOfa+'-'+num : stringOfa )

// Log to console
console.log(stringOfa.slice(1))


**partition in quick sort: start at low at swap large to low postion**

function partition(A, low, high){
  let pivot = A[high];
  
  //temp pivot index
  let i=low-1;
  for (let j=low; j<high; j++){
    if (A[j] <= pivot){
        //move i
        i=i+1;
        //swap A[i] with A[j] , move j to the lowest
        let temp= A[i];
        A[i]=A[j];
        A[j]=temp;
    }
  }
  i = i + 1;
  //swap A[i] with A[high]
    temp= A[i];
    A[i]=A[high];
    A[high]=temp;
  return i;
}
let A=[5,4,2,1,3];
console.log(A[partition(A, 0, 4)]);
console.log(A);
//round1 j=0, i=-1, A=[5,4,2,1,3];
//round2 j=1, i=-1, A=[5,4,2,1,3];
//round3 j=2, i=0,  A=[2,4,5,1,3];
//round3 j=3, i=1,  A=[2,1,5,4,3];
//end    i=2, A=[2,1,3,4,5];

