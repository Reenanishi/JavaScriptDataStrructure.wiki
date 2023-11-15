# Binary Search
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number}
 */
```
var search = function(nums, target) {
    let left = 0;
    let right = nums.length-1 ;


    while(left <= right){
        const mid = Math.floor((left+ right)/2);

        if (nums[mid]===target){
            return mid;
        }else if(nums[mid]<target){
            left = mid +1;
        }else{
            right =mid-1;
        }
    }
    return -1;
};
```


# Linear Search

```
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i; // Return the index if the target is found
    }
  }
  return -1; // Return -1 if the target is not found in the array
}

// Example usage:
const arrayToSearch = [2, 5, 8, 12, 16, 23, 38, 42, 50];
const targetValue = 23;

const result = linearSearch(arrayToSearch, targetValue);

if (result !== -1) {
  console.log(`Target ${targetValue} found at index ${result}.`);
} else {
  console.log(`Target ${targetValue} not found in the array.`);
}
```