#### 类型
基本类型：字符串、数值、布尔类型、null、undefined
复杂类型：对象、数组、函数

#### 引用
##### 2.1 对所有的引用使用 const ；不要使用 var
> 为什么？这能确保你无法对引用重新赋值，也不会导致出现 bug 或难以理解

```
const a = 1
```
##### 2.2 如果你一定需要可变动的引用，使用 let 代替 var
> 因为 let 是块级作用域，而 var 是函数作用域

**注意** let 和 const 都是块级作用域，只存在于它们被定义的区块内

#### 对象
##### 3.1 使用字面值创建对象
```
// bad
const item = new Object()

// good
const item = {}
```
##### 3.5 使用对象方法的简写
```
// bad
const atom = {
  value: 1,
  addValue: function (value) {
    return atom.value + value;
  },
};

// good
const atom = {
  value: 1,
  addValue(value) {
    return atom.value + value;
  },
};
```
#### 数组
```
const items = []
向数组添加元素时使用 Arrary#push 替代直接赋值

// 使用拓展运算符 ... 复制数组
const itemsCopy = [...items]

// 使用 Array#from 把一个类数组对象转换成数组
```

解构

#### 字符串
字符串使用单引号


函数
箭头函数
构造函数
模块
迭代器和生成器
属性
变量
提升
比较运算符和等号
代码块
注释
空白
逗号
分号
类型转换
命名规则
存取器
事件
jQuery
ECMAScript 5 兼容性
ECMAScript 6 编码规范
