`Http`协议中查询参数、`Cookie`等属性的值需要保存到`Hash`表中，方便查找。`C`中没有内置的`HashMap`，所以需要手动实现一个。用`C`语言实现一个`HashMap`并不容易，特将实现过程中碰到的问题记录如下.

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
采用哈希桶+链表来实现。考虑到`Http`协议中数据都为字符串，所以`key`跟`value`都是字符串。但这限制了容器的使用场景，后续需要将其改进为支持所有类型即使用`void *`。
确定了这样的数据结构后，大致实现算法已基本成型。主要考虑扩容、Rehash、内存释放等问题。

##扩容
哈希表是个动态查找表，其大小随程序的运行而改变。我们的目标是使其`CRUD`操作的时间复杂度为`O(1)`。定义负载因子为：

![](http://www.forkosh.com/mathtex.cgi?factor=capacity/size)

哈希表查找复杂度很大程度上取决于负载因子的大小，通常负载因子大于`0.75`我们需要对哈希表进行扩容。