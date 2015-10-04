# My Solution
###  Bonfire: Return Largest Numbers in Arrays - My Solution

***
* Create an array called largest to store the largest number in each array
``` javascript
function largestOfFour(arr) {
  largest = [];
  for(i=0; i< arr.length ; i++){
    largest[i] = Math.max.apply(null , arr[i]);
  }
  return largest;
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]], "");
```
* ```javascript 
Math.max ``` will find the largest number in the array and push it into the array largest