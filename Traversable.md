| 操作 | 方法 | 描述 |
| :------------- | :------------- | :------------- |
| Addition | ++ | 将两个遍历附加在一起，或将迭代器的所有元素附加到可遍历的元素上 |
| Map | map, flatMap, and collect | 通过对收集元素应用一些函数来生成一个新的集合
| Conversions转换 | toArray, toList, toIterable, toSeq, toIndexedSeq, toStream, toSet, toMap |, |
| Copying复制 | copyToBuffer and copyToArray | 复制到缓冲区或数组中 |
| Size info | isEmpty, nonEmpty, size, and hasDefiniteSize | Traversable的集合可以是有限的还是无限的。无限可穿越的收集的一个例子是自然数字流Stream.from(0)。该方法hasDefiniteSize指示集合是否可能是无限的。如果hasDefiniteSize返回true，那么收集肯定是有限的。如果它返回错误，集合还没有完全阐述，所以它可能是无限的或有限的 |
| Element 检索 | head, last, headOption, lastOption, and find | |
| Sub-collection 子集检索 | tail, init, slice, take, drop, takeWhile, dropWhile, filter, filterNot, withFilter | 返回由索引范围或某个谓词标识的一些子集合 |
| Subdivision 分区 | splitAt, span, partition, groupBy | 拆分成几个子集 |
| Element tests exists | forall, count ||
| Folds | foldLeft, foldRight, /:, :\, reduceLeft, reduceRight ||
| Specific folds | sum, product, min, max ||
| String 字符串操作 | mkString, addString, stringPrefix | converting a collection to a string |
| View 查看 | 由方法的两个重载变体组成view。视图是一个懒惰评估的集合
