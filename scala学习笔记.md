idea:
Error:(4, 8) Hello is already defined as object Hello  --sources配错

```
int 4字节，32位
Unit	对应于无值
Null	null或空引用
Nothing	每种其他类型的亚型; 不包括无值
Any	任何类型的超类型; 任何对象的类型为Any
AnyRef	任何引用类型的超类型
```

#### 字符串
	连接：concat()
	格式化：printf()和 format()

#### 数组
```
var z: Array[String] = new Array[String](3)
var z2 = new Array[String](3)
z(0) = "zara"
var z3 = Array("Maxsu", "Nancy", "Alen")
```

#### 集合
- Scala链表	Scala List[T]是T型链表
- Scala集	一组是相同类型的成对不同元素的集合
- Scala映射	映射是键/值对的集合，任何值都可以根据其键进行检索
- Scala元组	与数组或列表不同，元组可以容纳不同类型的对象
- Scala选项	Option[T]提供一个给定类型的零个或一个元素的容器
- Scala迭代器	迭代器不是集合，而是一种逐个访问集合元素的方法

```
ArratBuffer toArray
for(i <- 0 until b.length)
// 跳跃遍历
for(i <- 0 until (b.length, 2))
// 尾部遍历
for(i <- 0 (until b.length).reverse)
//
for(e <- b)
数组转换：

// 生成新map，反转key和value
for((key, value) <- maps) yield (value, key)
scala.collection.mutable.HashMap[String, Int]
SortedMap
LinkedHashMap

zip()
```

#### 模式匹配
```
x match {
  case _ =>
}
```

#### 提取器
