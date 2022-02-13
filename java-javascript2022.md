`
1)Statement 

#java
class OverloadMain  
{  
public static void main(String args[])  
{     
System.out.println("main method incoked");  
}  
}   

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

//my higher-order function
const strArray = ['JavaScript', 'Python', 'PHP', 'Java', 'C']; function mapForEach(arr, fn) 
{ const newArray = [];
for(let i = 0; i < arr.length; i++) { newArray.push( fn(arr[i]) ); } return newArray; 
}
const lenItemOfArray = mapForEach(strArray, function(item){ return item.length; }); 
console.log(lenItemOfArray);//[ 10, 6, 3, 4, 1 ] 

2)Number
Check if a number is even
Write a Java program to determine whether a number is prime or not
Split a number into its digits
find median


3)String
Substring
How many times does a character occur?
Repeated characters
Check whether a string contains another string and concatenate. 

Program to find the duplicate characters in a string 

#java
public class DuplicateCharacters {  
     public static void main(String[] args) {  
        String string1 = "Great responsibility";  
        int count;  
        //Converts given string into character array  
        char string[] = string1.toCharArray();  
        System.out.println("Duplicate characters in a given string: ");  
        //Counts each character present in the string  
        for(int i = 0; i <string.length; i++) {  
            count = 1;  
            for(int j = i+1; j <string.length; j++) {  
                if(string[i] == string[j] && string[i] != ' ') {  
                    count++;  
                    //Set string[j] to 0 to avoid printing visited character  
                    string[j] = '0';  
                }  
            }   

            //A character is considered as duplicate if count is greater than 1   

            if(count > 1 && string[i] != '0')  
                System.out.println(string[i]);  
        }  
    }  
}   

#javascript 
var string="Greatresponsibility";
var strin=string.split('');
var count;
for(let i=0;i<strin.length;i++){
count=1;
for(let j=i+1;j<strin.length;j++){
if(strin[j]==strin[i]){
count++;
strin[j]='0'
}
}
if(count>1 && strin[i]!='0') console.log(strin[i])
}


4)Array
insertion sort
#javascript 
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


Get nth element of array
Get last n elements of an array
Sort an array of strings alphabetically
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



Sort an array of numbers in descending order
Merge two arrays with duplicate values 

5)Class/objects 

#java
public class Puppy {
public Puppy() { } 
public Puppy(String name) { // This constructor has one parameter, name. }
} 

#javascript
class Person {
constructor(name) { this.name = name; } 
getName() { return this.name; } 
}
//usage
let john = new Person("John Doe");
let name = john.getName();
console.log(name); // "John Doe" 

Singleton class
6)Recursion Advanced


7)List,HashMap,Queue,Stack







`
