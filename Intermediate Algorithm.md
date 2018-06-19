<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">Sum All Numbers in a Range
</h3>
一个包含两个数字的数组。返回这两个数字和它们之间所有数字的和。
```javascript
var start = Math.min.apply(null, arr);
const reducer = (accumulator, currentValue) => accumulator + currentValue;
arr.reduce(reducer);
```

<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">Diff Two Arrays</h3>
返回两个数组的差异

```
function diff(arr1, arr2) {
  return arr1.filter(function(val, index) {
  	return arr2.indexOf(val) < 0;
  }).concat(arr2.filter(function(val, index) {
  	return arr1.indexOf(val) < 0;
  }));
}

diff([1, 2, 3, 5], [1, 2, 3, 4, 5]);
```
https://www.freecodecamp.cn/challenges/roman-numeral-converter
