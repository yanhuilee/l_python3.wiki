
<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">判断回文</h3>

```
function palindrome(str) {
  var new_str = str.replace(/\W+/g, "").replace(/\_+/g, "").replace(/\s+/g, "");
  console.log(new_str);
  var arr = new_str.split("").reverse().join("");
  if (arr.toLowerCase() == new_str.toLowerCase()) {
    return true;
  }
  return false;
}
```

<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">Title Case a Sentence 首字母大写</h3>

```
function titleCase(str) {
	return str.toLowerCase().split(" ").map(function(word) {
		return word.charAt(0).toUpperCase() + word.slice(1);
	}).join(' ');
}
```

<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">找出多个数组中的最大数</h3>
```
function largestOfFour(argument) {
	// 输入参数转换为数组 argument.slice(0)
	var args = Array.prototype.slice.call(argument, 0);
	var new_arr = [];
	$.each(args, function(index, val) {
		 var num = val.reduce(function(prev, current) {
		 	return (current > prev) ? current : prev;
		 });
		 new_arr.push(num);
	});
	return new_arr;
}
console.log(largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]));
```

<h3 style="margin-top: 1rem; color: rgb(61, 167, 66); font-size:16px;">截断字符串</h3>

如果字符串的长度比指定的参数num长，则把多余的部分用...来表示。

切记，插入到字符串尾部的三个点号也会计入字符串的长度。

但是，如果指定的参数num小于或等于3，则添加的三个点号不会计入字符串的长度。

```
function truncate(str, num) {
  // 请把你的代码写在这里\
  var three_dot = "...";
  if (num <= 3) {
    return str.substring(0, num) + three_dot;
  }
  if (str.length <= num) {
    return str;
  }
  return str.substring(0, num - three_dot.length) + three_dot;
}
```

```
	// 输入参数转换为数组 argument.slice(0)
	var args = Array.prototype.slice.call(argument, 0);
	// console.log(typeof args);
	// console.log(args instanceof Array);
```

str.repeat(num)
