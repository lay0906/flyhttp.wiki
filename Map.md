Http协议中查询参数、Cookie等属性的值需要保存到Hash表中，方便查找。C中没有内置的HashMap，所以需要手动实现一个。用C语言实现一个HashMap并不容易，特将实现过程中碰到的问题记录如下.

## 数据结构
```
typedef struct map_entry_s{
  char *key,*value;
  struct map_entry_s *next;
} map_entry_t;

typedef struct map_s{
  unsigned long size, capacity;
  map_entry_t **hash;
} map_t;
```
采用哈希桶+链表来实现。考虑到Http协议中数据都为字符串，所以key跟value都是字符串。但这限制了容器的使用场景，后续需要将其改进为支持所有类型即使用void *。
确定了这样的数据结构后，大致实现算法已基本成型。主要考虑扩容、Rehash、内存释放等问题。

##扩容
哈希表是个动态查找表，其大小随程序的运行而改变。我们的目标是使其`CRUD`操作的时间复杂度为`O(1)`。定义负载因子(load factor)为：

![](http://www.forkosh.com/mathtex.cgi?$a=capacity/size)

根据算法导论(2)定理11.2得：这种哈希表的平均一次查找成功率为：![](http://www.forkosh.com/mathtex.cgi?$O(1+a))， `Java`中当负载因子大于0.75将对哈希表进行扩容。


当确实需要扩容时，那么一次扩充多大容量呢？ 我们定义增长因子(grow facotr)为：

![](http://www.forkosh.com/mathtex.cgi?$growth-factor=newsize/size)

由算法导论17章平摊分析可得当`growth-factor>1`时，插入的平均复杂度为`O(1)`。

一个启发性的增长因子为2，stl::vector、redis的list等扩展因子都为2或者2次幂。
但，也有部分类库选择`growth-factor=1.5`或者其他小于2的数，如Java的ArrayList，VC的Vector及facebook的folly::vector等。传送门：[why FBVector choose 1.5 as growth factor](https://github.com/facebook/folly/blob/master/folly/docs/FBVector.md)

FBVector选择1.5基于不能使用realloc的前提。FBVector通过C++实现，在C++的容器一般选择Value semantic进行数据传递，即容器的元素是原数据的一个拷贝而不是指向原数据的指针。这个时候需要拷贝构造函数来进行初始化，而不是简单的bitwise copy。比如会出现下面的情况（代码仅为说明问题）
```
class A{
   void *p = this;
}
A a = new A();
A b = realloc(a,..);
#这个时候b->p=a, 它实际想要的结果为b->p=b;
```
我们的内存分配通常类似于buddy system，将空闲内存按2，4，8，16，32...等大小分为好几个空闲链表。即，如果使用2做为增长因子的话，那么新申请的空间将无法复用之前的空间，这对cache不友好。

经过上述分析，我们的哈希表选择Refrence semantic进行数据传递，load factor = 0.75, 扩容方式为malloc(因为还需要rehash，选择realloc没有优势)，既然不能使用realloc，所以选择growth factor = 1.5, initial size = 10.

##Rehash
假设a,b,c三个元素插入按顺序插入到哈希表，并且假设他们的hash值是一样的，那么根据前向插入原则，他们的顺序为
hash[ids]->c->b->a

若此时进行rehash，再次假设扩容后他们的哈希值仍然一样，那么若采用顺序读取并插入的后将得到：
hash[ids]->a->b->c

这样的结果并不符合我们的要求。若能保持原来的顺序，可以提高缓存的命中率（需要验证）。

不過，這看起來不好實現，時間複雜度可能為O(n^2)，或者將鏈表改為雙向鏈表，可能得不償失，暫不實現。

##内存释放
当mapRm("a")或者再次mapPut("a","a")，都需要free(entry->value)。容器内的free很可能造成double free或者指针悬垂。同时，若对栈上的对象进行free的话将会出现segment fault.，所以这需要在使用的时候非常小心才行。这也是STL采用Value semantic的原因之一吧。后续可以采用引用计数解决。