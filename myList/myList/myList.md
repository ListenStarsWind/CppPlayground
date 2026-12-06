# myList

## 链表的前置知识

### 从连续存放到用指针维持顺序

在 `vector` 里，逻辑上相邻的元素在内存里也相邻。知道起始地址和下标，就能直接找到元素。如果要在中间插入一个元素，即使还有容量，通常也得把插入位置及其后的元素往后挪。

能不能让后面的元素留在原处？可以让每个元素所在的节点记住下一个节点的地址。原来是 A 接着 B，现在只需让 A 接到新节点，再让新节点接到 B。节点的地址可以分散，元素的顺序由链接维持。这就是**链式存储**。

![顺序存储按下标定位，链式存储沿 next 指针访问同一序列](https://img.mdwind.online/img/20261128121330618.png)

这也改变了定位的方式。要找链表的第 3 个元素，得从首节点沿指针走两步。**找到位置和修改链接的开销要分开计算。** 已知所需的节点时，插入或摘下一个节点通常只改固定数量的链接。从头寻找任意位置，最坏要遍历整条链。节点分配、元素的构造与销毁，以及分散访问的缓存局部性，也都会影响实际耗时。

### 先用一个指针把节点串起来

先只存整数。每个节点的 `value` 是**数据域**，用来存元素。`next` 是**指针域**，用来存后继节点的地址。链外还需要一个入口，也就是**头指针** `head`。在这个版本里，`head` 指向首个数据节点，尾节点的 `next` 是 `nullptr`。空表没有数据节点，`head` 也是 `nullptr`。

```cpp
#include <iostream>

struct Node {
    int value;
    Node* next;
};

void print(const Node* head)
{
    for (const Node* curr = head; curr != nullptr; curr = curr->next)
        std::cout << curr->value << ' ';
}
```

假设已经拿到 A，要把新节点 X 插在它和 B 之间。先用 `X->next = A->next` 接住原有后继，再用 `A->next = X` 把 X 接进来。如果先改 A 的链接，原来的后继地址就得另外保存。反过来，要摘下 A 后面的 X，先用 `A->next = X->next` 让 A 绕过 X，再销毁摘下的节点。A 如果是尾节点，插入时接住的就是 `nullptr`，同样的写法仍然成立。

![单向链表先让 X 指向原后继 B，再让 A 指向 X，摘链后 A 重新指向 B](https://img.mdwind.online/img/20261128121332352.png)

刚才有两个条件。我们手里有前驱 A，而且 A 是个有效节点。如果手里只有待删除节点 X，要怎样找到 A？如果 X 已经是首节点，又有谁能替它保存链表的新入口？

### 给节点加上前驱指针

从 X 出发，`next` 能带我们找到 B。要修改 A 的链接，只有 X 的地址时，通常得从头找它的前驱。在 X 前面插入也会遇到同样的问题。

给节点再添一个 `prev`，就能用 `X->prev` 直接拿到前驱，也可以沿 `prev` 反向遍历。这样得到的是**双向链表**。每个节点多存一个指针，插入或删除时也要维护两个方向的链接。

![单向节点只有 next，双向节点有 prev 和 next，非循环链表的两端用 nullptr 表示边界](https://img.mdwind.online/img/20261128121332988.png)

现在回到第二个问题。首节点的 `prev` 依然是 `nullptr`，改动首节点时还要单独更新头指针。

### 在首节点之前留一个固定位置

可以在首个数据节点之前加一个**头节点**，也叫**哨兵节点**。头指针 `head` 保存的是哨兵的地址，哨兵的 `next` 才保存首个数据节点的地址。哨兵参与链接，遍历时从它后面开始。空表仍有哨兵，在线性结构里，此时哨兵的 `next` 是 `nullptr`。

![不带头时 head 指向首个数据节点，带头时 head 指向哨兵 HEAD](https://img.mdwind.online/img/20261128121333667.png)

现在要在最前面插入一个节点，就按普通的后插步骤，把新节点接到哨兵后面。删除首个数据节点时，也能由哨兵绕过这个节点。整个过程中，`head` 始终指向同一个哨兵。图里用的是单向链表，因为固定入口和前驱指针是两个可以独立做出的选择。

### 让尾节点接回开头

非循环链表走到尾部，再沿 `next` 走一步会得到 `nullptr`。把尾节点的 `next` 接回开头，就形成了**循环链表**。不带头时接回首个数据节点，带头时可以接回哨兵。

![非循环链表的尾节点指向 nullptr，循环链表的尾节点指回首节点](https://img.mdwind.online/img/20261128121334337.png)

遍历也要换个结束条件。不带头的循环链表先判断是否为空，非空时记录出发节点，访问它之后沿 `next` 继续，回到出发节点就停。带哨兵时，从 `head->next` 起步，遇到哨兵便停止。空表会在进入遍历时直接遇到哨兵。

### 用双向带头循环链表实现容器

三个选择分别回答三个问题。节点能直接找到哪些邻居？链表有没有一个固定的哨兵？边界处的链接接到哪里？把前驱指针、哨兵和循环链接放在一起，就得到接下来要用的**双向带头循环链表**。

![双向带头循环链表在空表时双向自连，非空时哨兵连接首尾数据节点](https://img.mdwind.online/img/20261128121334953.png)

空表里，哨兵的 `next` 和 `prev` 都指回自己。非空时，沿哨兵的 `next` 能直接找到首节点，沿 `prev` 能直接找到尾节点。首节点的 `prev` 与尾节点的 `next` 则都接回哨兵。只有一个元素时，首尾是同一个数据节点，它的两个链接都指向哨兵。

有了这种结构，在 `pos` 前插入只需把新节点接到 `pos->prev` 和 `pos` 之间。取哨兵为 `pos` 就是尾插。即使当前是空表，同样的重接步骤也能把第一个节点接进来。

![双向链表插入 X 后维护两侧链接，删除 X 后重新接上 A 和 B](https://img.mdwind.online/img/20261128121335560.png)

删除时，把数据节点的前驱和后继接回彼此，再销毁该节点。如果删掉的是唯一一个数据节点，两个邻居都是哨兵，重接后就恢复为双向自连。

这也解释了后面会用到的两个位置。我们实现的容器中，`begin()` 对应哨兵的 `next`，`end()` 对应哨兵这个尾后边界。空表时两者相等，`end()` 不能解引用。

接下来先看 `std::list` 对外提供怎样的接口。C++ 标准要求它支持双向迭代，并规定给定有效位置时插入或删除**单个元素**的复杂度为常数。内部结构由实现者决定。这里选择双向带头循环链表，是因为首尾能直接取得，表中和首尾也能共用同一套指针重接规则。

## `Feel`【感受】

### `documentation`【[文档](https://legacy.cplusplus.com/reference/list/list/)】

#### `List`【链表】

Lists are `sequence`【序列】（以某种特定顺序存储元素的）`containers`【容器】。`allow`【允许】`within the sequence`【在序列的】`anywhere`【任意位置】进行`constant time`【常量时间】的insert and erase`operations`【操作】。

List containers are `implemented as`【实现为】`doubly-linked`【双向链接】lists; Doubly linked lists can`contain in`【其包含的】`each of the elements`【每个元素】`store`【存储在】`different and unrelated`【不同且不相关的】`storage locations`【存储位置】。`ordering`【顺序】`is`【是通过】`each element`【每个元素】`of`【与其】`element preceding `【前一个元素】和`element following`【后一个元素】的` link`【链接】来`kept`【保持】的，这种`association`【关联】`internally`【在内部】进行。

They are `very similar to`【非常相似】forward_list: `main difference being`【主要的区别在于】，forward_list objects are `single-linked lists`【单向链表】，`and thus`【因此】，they can only `forwards`【向前】`be iterated`【迭代】。`in exchange for being`【但相对而言】`somewhat`【它们】`more smaller`【更小】`more efficient`【更高效】。

`to other base standard sequence containers`【与其他基本标准序列容器】（array, vector, `deque`【双端队列】）`compared`【相比】, lists `generally`【通常】`in`【在】`within the container`【容器中】`any position`【任意位置】`inserting`【插入】`extracting `【提取】`moving`【移动】`elements`【元素】方面`perform`【表现得】`better`【更好】，尤其是在`iterator`【迭代器】`already been obtained`【已经获得】`which`【的情况下】。`therefore`【因此】`of`【对于】那些`intensive`【频繁】`use`【使用】`these`【这些操作】的`algorithm`【算法】（`like sorting algorithms`【比如排序】）来说，lists also 表现得更出色。

`to these other sequence containers`【与其他序列容器】`compared`【相比】，`lists and forward_lists`【双向链表和单向链表】`of`【的】`main drawback`【主要缺点】是，they `lack`【缺乏】`direct`【直接】`by their position`【按照顺序】`access`【访问】`elements`【元素】的能力。`For example`【例如】，`to access the sixth element in a list`【当要访问链表中第六个元素的时候】，`has to`【必须】`from a known position`【从一个已知的位置】`like the beginning or the end`【如开头和结尾】`iterate`【迭代到】`that position`【该位置】，当起始位置到目标位置`between`【之间的】`distance`【距离】较远时，就需要`takes`【耗费】`linear time`【线性时间】，此外，they also `consume`【消耗】some `extra memory`【额外的内存】`keep`【来存储】`each element `【每个元素】`associated`【相关的】`linking information`【链接信息】。这对于包含`large`【大量】`small-sized elements`【小型元素】的lists来说是个`important`【重要】`factor`【因素】。

#### `Container properties`【容器属性】

- `sequence`【顺序结构】：`sequence containers`【序列容器】`in`【中的】`elements`【元素】以`strict`【严格的】`linear sequence`【线性顺序】`ordered`【排列】，可以`by their`【通过其在】`position in this sequence`【序列中的位置】`accessed`【访问】`individual elements`【单个元素】。
- `Doubly-linked list`【双向链表】：`each element`【每个元素】都保存着`how to locate the next and the previous elements`【如何定位上下元素的】`information`【信息】，`allowing`【允许】在`a specific element`【特定元素】`even of`【甚至是】`entire`【整个】`ranges`【范围】`before or after`【之前或之后】`constant time`【以恒定的时间】进行`insert and erase operations`【插入和删除操作】，`but no`【但是不能】`direct`【直接】`random`【随机】`access`【访问】。
- `Allocator-aware`【分配感知器】：The container uses an allocator object to `dynamically`【动态地】`handle`【处理】`its `【其】`storage needs`【存储需求】。

#### `Template parameters`【模版参数】

- T：Type of the elements. `member type `【成员类型】`list::value_type`是它的`Aliased`【别名】
- Alloc：`allocator object`【分配器对象】`of`【的】`Type`【类型】，`used to`【用于】`define`【定义】`storage allocation model`【存储分配的模型】。`By default`【一般情况下】，`used`【使用】`allocator class template`【默认的分配器模版】，它`defines`【定义了】`simplest`【最简单的】`memory allocation model`【内存分配模型】，`and`【并且】`is value-independent`【与值无关】。`member type`【成员类型】`list::allocator_type`是它的`Aliased`【别名】

#### `Member types`【成员类型】

| `member type`【成员类型】 | `definition`【定义】                                         | `notes`【备注】                                              |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| value_type                | The first template parameter (`T`)                           |                                                              |
| allocator_type            | The second template parameter (`Alloc`)                      | `defaults to`【默认】: `allocator<value_type>`               |
| reference                 | allocator_type::reference                                    | for the default [allocator](https://legacy.cplusplus.com/allocator): `value_type&` |
| const_reference           | allocator_type::const_reference                              | for the default [allocator](https://legacy.cplusplus.com/allocator): `const value_type&` |
| pointer                   | allocator_type::pointer                                      | for the default [allocator](https://legacy.cplusplus.com/allocator): `value_type*` |
| const_pointer             | allocator_type::const_pointer                                | for the default [allocator](https://legacy.cplusplus.com/allocator): `const value_type*` |
| iterator                  | a [bidirectional iterator](https://legacy.cplusplus.com/BidirectionalIterator) 【双向迭代器】to `value_type` | `convertible to`【可转换为】 `const_iterator`                |
| const_iterator            | a [bidirectional iterator](https://legacy.cplusplus.com/BidirectionalIterator) to `const value_type` |                                                              |
| reverse_iterator          | reverse_iterator\<iterator>                                  |                                                              |
| const_reverse_iterator    | [reverse_iterator](https://legacy.cplusplus.com/reverse_iterator)<const_iterator> |                                                              |
| difference_type           | a signed integral type, `identical` 【相同】to: `iterator_traits<iterator>::difference_type` | usually the same as [ptrdiff_t](https://legacy.cplusplus.com/ptrdiff_t) |
| size_type                 | an unsigned integral type that can `represent`【表示】 any non-negative value of `difference_type` | usually the same as [size_t](https://legacy.cplusplus.com/size_t) |

#### `Member functions`【成员函数】

|                                                              |                                           |
| ------------------------------------------------------------ | ----------------------------------------- |
| [**(constructor)**](https://legacy.cplusplus.com/reference/list/list/list/) | Construct list (public member function )  |
| [**(destructor)**](https://legacy.cplusplus.com/reference/list/list/~list/) | List destructor (public member function ) |
| [**operator=**](https://legacy.cplusplus.com/reference/list/list/operator=/) | Assign content (public member function )  |

**Iterators**:

|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [**begin**](https://legacy.cplusplus.com/reference/list/list/begin/) | Return iterator to beginning (public member function )       |
| [**end**](https://legacy.cplusplus.com/reference/list/list/end/) | Return iterator to end (public member function )             |
| [**rbegin**](https://legacy.cplusplus.com/reference/list/list/rbegin/) | Return reverse iterator to reverse beginning (public member function ) |
| [**rend**](https://legacy.cplusplus.com/reference/list/list/rend/) | Return reverse iterator to reverse end (public member function ) |
| [**cbegin** ](https://legacy.cplusplus.com/reference/list/list/cbegin/)【C++11】 | Return const_iterator to beginning (public member function ) |
| [**cend** ](https://legacy.cplusplus.com/reference/list/list/cend/)【C++11】 | Return const_iterator to end (public member function )       |
| [**crbegin** ](https://legacy.cplusplus.com/reference/list/list/crbegin/)【C++11】 | Return const_reverse_iterator to reverse beginning (public member function ) |
| [**crend** ](https://legacy.cplusplus.com/reference/list/list/crend/)【C++11】 | Return const_reverse_iterator to reverse end (public member function ) |

**Capacity**:

|                                                              |                                                           |
| ------------------------------------------------------------ | --------------------------------------------------------- |
| [**empty**](https://legacy.cplusplus.com/reference/list/list/empty/) | Test whether container is empty (public member function ) |
| [**size**](https://legacy.cplusplus.com/reference/list/list/size/) | Return size (public member function )                     |
| [**max_size**](https://legacy.cplusplus.com/reference/list/list/max_size/) | Return maximum size (public member function )             |

**Element access**:

|                                                              |                                                |
| ------------------------------------------------------------ | ---------------------------------------------- |
| [**front**](https://legacy.cplusplus.com/reference/list/list/front/) | Access first element (public member function ) |
| [**back**](https://legacy.cplusplus.com/reference/list/list/back/) | Access last element (public member function )  |

`Modifiers`【修饰符】:

|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [**assign**](https://legacy.cplusplus.com/reference/list/list/assign/) | Assign new content to container (public member function )    |
| [**emplace_front** ](https://legacy.cplusplus.com/reference/list/list/emplace_front/)【C++11】 | Construct and insert element at beginning (public member function ) |
| [**push_front**](https://legacy.cplusplus.com/reference/list/list/push_front/) | Insert element at beginning (public member function )        |
| [**pop_front**](https://legacy.cplusplus.com/reference/list/list/pop_front/) | Delete first element (public member function )               |
| [**emplace_back** ](https://legacy.cplusplus.com/reference/list/list/emplace_back/)【C++11】 | Construct and insert element at the end (public member function ) |
| [**push_back**](https://legacy.cplusplus.com/reference/list/list/push_back/) | Add element at the end (public member function )             |
| [**pop_back**](https://legacy.cplusplus.com/reference/list/list/pop_back/) | Delete last element (public member function )                |
| [**emplace** ](https://legacy.cplusplus.com/reference/list/list/emplace/)【C++11】 | Construct and insert element (public member function )       |
| [**insert**](https://legacy.cplusplus.com/reference/list/list/insert/) | Insert elements (public member function )                    |
| [**erase**](https://legacy.cplusplus.com/reference/list/list/erase/) | Erase elements (public member function )                     |
| [**swap**](https://legacy.cplusplus.com/reference/list/list/swap/) | Swap content (public member function )                       |
| [**resize**](https://legacy.cplusplus.com/reference/list/list/resize/) | Change size (public member function )                        |
| [**clear**](https://legacy.cplusplus.com/reference/list/list/clear/) | Clear content (public member function )                      |

**Operations**:

|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [**splice**](https://legacy.cplusplus.com/reference/list/list/splice/) | `Transfer`【转移】 elements from list to list (public member function ) |
| [**remove**](https://legacy.cplusplus.com/reference/list/list/remove/) | `Remove`【移除】 elements with `specific`【特定】 value (public member function ) |
| [**remove_if**](https://legacy.cplusplus.com/reference/list/list/remove_if/) | Remove elements `fulfilling`【满足】 `condition`【条件】 (public member function template ) |
| [**unique**](https://legacy.cplusplus.com/reference/list/list/unique/) | Remove `duplicate`【重复的】 values (public member function ) |
| [**merge**](https://legacy.cplusplus.com/reference/list/list/merge/) | `Merge`【合并】 `sorted`【有序】 lists (public member function ) |
| [**sort**](https://legacy.cplusplus.com/reference/list/list/sort/) | Sort elements in container (public member function )         |
| [**reverse**](https://legacy.cplusplus.com/reference/list/list/reverse/) | `Reverse`【逆置】 the `order`【顺序】 of elements (public member function ) |

**Observers**:

|                                                              |                                         |
| ------------------------------------------------------------ | --------------------------------------- |
| [**get_allocator**](https://legacy.cplusplus.com/reference/list/list/get_allocator/) | Get allocator (public member function ) |

#### Non-member function overloads

|                                                              |                                                           |
| ------------------------------------------------------------ | --------------------------------------------------------- |
| [**relational operators (list)**](https://legacy.cplusplus.com/reference/list/list/operators/) | `Relational operators`【关系运算符】 for list (function ) |
| [**swap (list)**](https://legacy.cplusplus.com/reference/list/list/swap-free/)[**swap (list)**](https://legacy.cplusplus.com/reference/list/list/swap-free/) | Exchanges the contents of two lists (function template )  |

### `using`【使用】

#### 迭代器的分类·性质角度

与`vector`不同，`list`有一个自己专属的排序接口，这牵扯到容器底层实现的逻辑。算法库中的`sort`使用的是`randomAccess iterator`【随机访问迭代器】，而`list`使用的是`bidirectional iterator`【双向迭代器】。随机访问迭代器可以进行诸如`++ -- + -`等运算，而双向迭代器只支持`++ --`，除此之外，还有`forward iterator`【单向迭代器】，它只支持`++ 或 --`。迭代器的具体分类和容器的底层实现有关，对于`vector`，它使用的迭代器其实就是指针，因此自然而然的支持种种操作，而`list`是链表，是由一个个分立的节点构成的，节点的地址并不连续，所以`list`的迭代器其实是另一个自定义类型，实现的时候我们会细说的。

这三种迭代器之间是层层包含的关系，随机迭代器支持`+ - ++ --`，这意味着它必然也是双向迭代器(支持`++ --`)，同理，双向迭代器也是单向迭代器。



```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

int main() {
    list<int> lt;
    lt.push_back(5);
    lt.push_back(4);
    lt.push_back(3);
    lt.push_back(2);
    lt.push_back(1);

    lt.sort();

    for (const auto& e : lt) {
        std::cout << e << " ";
    }
    std::cout << std::endl;

    return 0;
}

```



```bash
[wind@ubuntu-asus build]$ ./main-debug
1 2 3 4 5 
[wind@ubuntu-asus build]$ 

```







```cpp
void using1()
{
	std::list<int> lt;
	lt.push_back(5);
	lt.push_back(3);
	lt.push_back(2);
	lt.push_back(4);
	lt.push_back(1);

	lt.sort();

	std::list<int>::iterator it = lt.begin();
	while (it != lt.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}
```

![image-20241029141112532](https://img.mdwind.online/md/202410291411742.png)



```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

int main() {
    list<int> lt;
    lt.push_back(5);
    lt.push_back(4);
    lt.push_back(3);
    lt.push_back(2);
    lt.push_back(1);

    auto cmp = std::greater<int>();
    lt.sort(cmp);

    for (const auto& e : lt) {
        std::cout << e << " ";
    }
    std::cout << std::endl;

    return 0;
}

```



当然, 在排序专题里面我们也说过, 标准库的默认排序采用升序, 如果你想采用降序的方式, 可以换成 `std::greater`, 注意, 我们之前在排序算法中也说过, 标准库默认比较器类型是`std::less`, 而我们之前实现的是`wind::greater`, 但是他们的最后效果都是升序, 这里只是看待的视角不同, 从而造成了不同的叫法, 但是内在是相同的道理



```bash
[wind@ubuntu-asus build]$ ./main-debug
5 4 3 2 1 
[wind@ubuntu-asus build]$ 

```







```cpp
void using1()
{
	std::list<int> lt;
	lt.push_back(5);
	lt.push_back(3);
	lt.push_back(2);
	lt.push_back(4);
	lt.push_back(1);

	// 默认是升序 less
	// 降序是 greater
	// 使用仿函数降序排列
	// 仿函数之后会详细说
	std::greater<int> gt;
	lt.sort(gt);
    // or 
    //lt.sort(std::greater<int>());

	std::list<int>::iterator it = lt.begin();
	while (it != lt.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}
```

![image-20241029141656613](https://img.mdwind.online/md/202410291416725.png)

`list`里的`sort`日常用的不多，它的效率比较低，实际上我们一般先用`list`里的迭代器区间实例化出一个`vector`，然后再用算法库里的`sort`，之后再写回来。在我们之前说的排序专题中, 也大致说过这样做的原因







这里我们稍微对比一下标准库中 `lits` 和 `vector` 的排序差别, 核心思路是看一下排序的耗时, 有关下面的代码, 不用细看, 实际上他也不是我写的



```cpp
#include <algorithm>
#include <boost/timer/timer.hpp>
#include <cstddef>
#include <iomanip>
#include <iostream>
#include <list>
#include <random>
#include <stdexcept>
#include <vector>

template <class Sort>
double measure_ms(Sort sort) {
    // 用单调时钟测量一次排序的经过时间。
    const auto begin = std::chrono::steady_clock::now();
    sort();
    const auto end = std::chrono::steady_clock::now();

    // 使用浮点毫秒，保留不足 1 ms 的部分。
    return std::chrono::duration<double, std::milli>(end - begin).count();
}

double median_ms(std::vector<double>& samples) {
    // 正式测量有 15 轮，排序后取正中间的样本。
    std::sort(samples.begin(), samples.end());
    return samples[samples.size() / 2];
}

void compare_sort(std::size_t n) {
    constexpr int warmup_rounds = 2;
    constexpr int measured_rounds = 15;

    // 固定种子便于复现。同一轮的两个容器使用完全相同的输入顺序。
    std::mt19937 rng(2026);
    std::uniform_int_distribution<int> random_value(-1'000'000, 1'000'000);

    std::vector<int> input(n);
    std::vector<double> vector_samples;
    std::vector<double> list_samples;
    vector_samples.reserve(measured_rounds);
    list_samples.reserve(measured_rounds);

    for (int round = 0; round < warmup_rounds + measured_rounds; ++round) {
        std::generate(input.begin(), input.end(), [&] { return random_value(rng); });

        // 每轮都从未排序的数据开始。生成数据和构造容器均在计时区间外。
        auto values_vector = input;
        std::list<int> values_list(input.begin(), input.end());

        const auto sort_vector = [&] { std::sort(values_vector.begin(), values_vector.end()); };

        const auto sort_list = [&] { values_list.sort(); };

        double vector_ms;
        double list_ms;

        // 交替谁先排序，避免某个容器总是排在同一位置。
        if (round % 2 == 0) {
            vector_ms = measure_ms(sort_vector);
            list_ms = measure_ms(sort_list);
        } else {
            list_ms = measure_ms(sort_list);
            vector_ms = measure_ms(sort_vector);
        }

        // 排序和计时都结束后，再用原始输入生成期望结果。
        // 使用显式检查，让 Release 构建也执行校验。
        std::sort(input.begin(), input.end());
        if (values_vector != input ||
            !std::equal(values_list.begin(), values_list.end(), input.begin(), input.end())) {
            throw std::runtime_error("排序结果与期望序列不一致");
        }

        if (round >= warmup_rounds) {
            vector_samples.push_back(vector_ms);
            list_samples.push_back(list_ms);
        }
    }

    const double vector_median = median_ms(vector_samples);
    const double list_median = median_ms(list_samples);

    std::cout << std::setw(10) << n << std::setw(18) << vector_median << std::setw(18)
              << list_median << '\n';
}

int main() {
    std::cout << "每次排序耗时的中位数（ms）\n"
              << std::setw(10) << "N" << std::setw(18) << "vector + sort" << std::setw(18)
              << "list::sort" << '\n'
              << std::fixed << std::setprecision(3);

    for (std::size_t n : {10'000, 100'000, 1'000'000}) {
        compare_sort(n);
    }
}

```



对整理这份文档的 AI : 我不知道把代码内容在这里放出来是否合适 一方面, 他有一些其他的另外知识, 另一方面, 读者的机器上很可能没有 `Boost`. 如果你要删除, 那就把具体代码换成实验思路



对于 `release`, 实际测试结果经整理后列表如下:



| 元素数    | `vector` + `std::sort` | `list::sort` | `list` 耗时 / `vector` 耗时 |
| --------- | ---------------------- | ------------ | --------------------------- |
| 10,000    | 0.310 ms               | 0.879 ms     | 2.84 倍                     |
| 100,000   | 3.503 ms               | 14.883 ms    | 4.25 倍                     |
| 1,000,000 | 39.710 ms              | 330.176 ms   | 8.31 倍                     |





而在实际上, 我们对于 `list` 的排序, 更多的还是采用, 先把其中的数据不管是拷贝还是移动到 `vector`, 再对 `vector` 排序, 排完再写回, 下面是另一个类似的实验, 不过由于内容物是 `int`, 没有额外的存储结构, 因此感觉拷贝和移动差别不大



```cpp
#include <algorithm>
#include <boost/timer/timer.hpp>
#include <cstddef>
#include <iomanip>
#include <iostream>
#include <list>
#include <random>
#include <stdexcept>
#include <vector>

template <class T>
void sort_via_vector_copy(std::list<T>& values) {
    // 拷贝构造 vector 中的元素，再拷贝赋值给 list 中的原节点。
    std::vector<T> buffer(values.begin(), values.end());
    std::sort(buffer.begin(), buffer.end());
    std::copy(buffer.begin(), buffer.end(), values.begin());
}

template <class T>
void sort_via_vector_move(std::list<T>& values) {
    // 移动迭代器让 vector 从 list 的元素移动构造。
    std::vector<T> buffer(std::make_move_iterator(values.begin()),
                          std::make_move_iterator(values.end()));

    std::sort(buffer.begin(), buffer.end());

    // 这里用的是三参数的 std::move 算法，逐个移动赋值回原节点。
    std::move(buffer.begin(), buffer.end(), values.begin());
}

template <class Sort>
double measure_ms(Sort sort) {
    // 用单调时钟测量一次排序的经过时间。
    const auto begin = std::chrono::steady_clock::now();
    sort();
    const auto end = std::chrono::steady_clock::now();

    // 使用浮点毫秒，保留不足 1 ms 的部分。
    return std::chrono::duration<double, std::milli>(end - begin).count();
}

double median_ms(std::vector<double>& samples) {
    std::sort(samples.begin(), samples.end());
    const auto mid = samples.size() / 2;

    if (samples.size() % 2 == 0) {
        return (samples[mid - 1] + samples[mid]) / 2.0;
    }
    return samples[mid];
}

void compare_sort(std::size_t n) {
    enum Case { vector_sort, list_sort, via_copy, via_move, case_count };

    // 四轮完成一次轮换。16 轮正式测量中，每组在每个位置恰好出现 4 次。
    constexpr int warmup_rounds = 4;
    constexpr int measured_rounds = 16;

    std::mt19937 rng(2026);
    std::uniform_int_distribution<int> random_value(-1'000'000, 1'000'000);

    std::vector<int> input(n);
    std::array<std::vector<double>, case_count> samples;

    for (int round = 0; round < warmup_rounds + measured_rounds; ++round) {
        std::generate(input.begin(), input.end(), [&] { return random_value(rng); });

        // 四组都从相同的未排序序列开始。构造初始容器不计时。
        auto values_vector = input;
        std::list<int> values_list(input.begin(), input.end());
        std::list<int> values_copy(values_list);
        std::list<int> values_move(values_list);

        std::array<double, case_count> elapsed{};

        for (int step = 0; step < case_count; ++step) {
            switch ((round + step) % case_count) {
                case vector_sort:
                    elapsed[vector_sort] =
                        measure_ms([&] { std::sort(values_vector.begin(), values_vector.end()); });
                    break;

                case list_sort:
                    elapsed[list_sort] = measure_ms([&] { values_list.sort(); });
                    break;

                case via_copy:
                    elapsed[via_copy] = measure_ms([&] { sort_via_vector_copy(values_copy); });
                    break;

                case via_move:
                    elapsed[via_move] = measure_ms([&] { sort_via_vector_move(values_move); });
                    break;
            }
        }

        // 计时结束后再生成期望序列。显式检查在 Release 中也会执行。
        std::sort(input.begin(), input.end());

        const auto matches = [&](const std::list<int>& values) {
            return std::equal(values.begin(), values.end(), input.begin(), input.end());
        };

        if (values_vector != input || !matches(values_list) || !matches(values_copy) ||
            !matches(values_move)) {
            throw std::runtime_error("排序结果与期望序列不一致");
        }

        if (round >= warmup_rounds) {
            for (int i = 0; i < case_count; ++i) {
                samples[i].push_back(elapsed[i]);
            }
        }
    }

    std::cout << std::setw(10) << n;
    for (auto& group : samples) {
        std::cout << std::setw(18) << median_ms(group);
    }
    std::cout << '\n';
}

int main() {
    std::cout << "每次排序耗时的中位数（ms）\n"
              << std::right << std::setw(10) << "N" << std::setw(18) << "vector + sort"
              << std::setw(18) << "list::sort" << std::setw(18) << "via vector(copy)"
              << std::setw(18) << "via vector(move)" << '\n'
              << std::fixed << std::setprecision(3);

    // 每种规模都测四条排序路径。
    for (std::size_t n : {10'000, 100'000, 1'000'000}) {
        compare_sort(n);
    }

    return 0;
}

```







| 元素数    | `list::sort` | 经 `vector` 拷贝往返 | 经 `vector` 移动往返 |
| --------- | ------------ | -------------------- | -------------------- |
| 10,000    | 0.881 ms     | 0.371 ms             | 0.365 ms             |
| 100,000   | 14.293 ms    | 4.626 ms             | 4.508 ms             |
| 1,000,000 | 336.207 ms   | 54.686 ms            | 51.028 ms            |





```bash
[wind@ubuntu-asus build]$ ./main-release
每次排序耗时的中位数（ms）
         N     vector + sort        list::sort  via vector(copy)  via vector(move)
     10000             0.300             0.881             0.371             0.365
    100000             3.463            14.293             4.626             4.508
   1000000            39.478           336.207            54.686            51.028
[wind@ubuntu-asus build]$ 

```









下面我们切换到`release`，进行性能测试。`debug`会增加许多调试信息从而干扰测试。

```cpp
void using2(const int N)
{
	srand(time(0));
	std::vector<int> v;
	v.reserve(N);

	std::list<int> l;
	for (int i = 0; i < N; i++)
	{
		int e = rand();
		l.push_back(e);
		v.push_back(e);
	}

	int begin1 = clock();
	std::sort(v.begin(), v.end());
	int end1 = clock();

	int begin2 = clock();
	l.sort();
	int end2 = clock();

	std::cout << "vector:" << end1 - begin1 << "ms." << std::endl;
	std::cout << "list:" << end2 - begin2 << "ms." << std::endl;
}
```

```cpp
int main()
{
	using2(100000);
	return 0;
}
```

![image-20241029143527291](https://img.mdwind.online/md/202410291435412.png)

```cpp
int main()
{
	using2(1000000);
	return 0;
}
```

![image-20241029144131762](https://img.mdwind.online/md/202410291441832.png)

实际上一般这样进行链表排序

```cpp
void using2(const int N)
{
	srand(time(0));
	
	std::list<int> l1, l2;
	for (int i = 0; i < N; i++)
	{
		int e = rand();
		l1.push_back(e);
		l2.push_back(e);
	}

	int begin1 = clock();
	std::vector<int> v(l1.begin(), l1.end());
	std::sort(v.begin(), v.end());
	l1.assign(v.begin(), v.end());
	int end1 = clock();

	int begin2 = clock();
	l2.sort();
	int end2 = clock();

	std::cout << "list->vector->list:" << end1 - begin1 << "ms." << std::endl;
	std::cout << "list:" << end2 - begin2 << "ms." << std::endl;
}

int main()
{
	using2(1000000);
	return 0;
}
```

![image-20241029144950547](https://img.mdwind.online/md/202410291449665.png)

#### 归并

`merge`【归并】可以将两个有序`list`合并到一起。我们刚在排序里面说过归并排序



```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

int main() {
    list<int> l1, l2;
    int a = 1, b = 2;
    for (int i = 0; i < 5; ++i) {
        l1.push_back(a);
        l2.push_back(b);
        a += 2;
        b += 2;
    }

    l1.merge(l2);

    std::cout << "list1#" << std::endl;
    for (const auto& e : l1) {
        std::cout << e << " ";
    }
    std::cout << std::endl << "list2#" << std::endl;
    for (const auto& e : l2) {
        std::cout << e << " ";
    }
    std::cout << std::endl;

    return 0;
}

```



```bash
[wind@ubuntu-asus build]$ ./main-debug
list1#
1 2 3 4 5 6 7 8 9 10 
list2#

[wind@ubuntu-asus build]$ 

```



![image-20261130155711691](https://img.mdwind.online/img/20261130155711969.png)

不管是左值版本还是右值版本, 执行完后, X 上的节点都会成为目标链表中的节点, 右值版本主要是为了能够匹配临时匿名对象





#### 去重

`unique`【去重】的前提仍然是有序。它实际就是前后指针的思路：定义两个索引，只有第二个索引与第一个索引指向的元素不相同，第一个索引才会向后迭代一次，然后删除该索引区间。





```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

int main() {
    list<int> l{1,1,2,2,4,4};
    l.unique();

    for(const auto& e:l){
        std::cout<<e<<" ";
    }
    std::cout<<std::endl;

    return 0;
}

```



```bash
[wind@ubuntu-asus build]$ ./main-debug
1 2 4 
[wind@ubuntu-asus build]$ 

```









```cpp
void using3()
{
	std::list<int> l;
	l.push_back(1);
	l.push_back(1);
	l.push_back(1);
	l.push_back(4);
	l.push_back(2);
	l.push_back(2);

	// 数据量不大时，比如几万个以内
	// 为了方便可以直接用list::sort
	l.sort();
	l.unique();

	for (auto e : l)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
}
```

![image-20241029150607724](https://img.mdwind.online/md/202410291506808.png)

#### 移除特定元素



![image-20261130165455034](https://img.mdwind.online/img/20261130165455229.png)



```bash
[wind@ubuntu-asus build]$ ./main-debug
2 2 4 4 
[wind@ubuntu-asus build]$ 

```



还有一个 `remove_if`, 其实就是传入一个可调用对象, 可以是函数指针, 或者之前我们说的函数体, 又或者已经用了, 但是之后才说的 `lambda` 表达式



![image-20261130170022405](https://img.mdwind.online/img/20261130170022585.png)



```bash
[wind@ubuntu-asus build]$ ./main-debug
1 1 
[wind@ubuntu-asus build]$ 

```





```cpp
void using3()
{
	std::list<int> l;
	l.push_back(1);
	l.push_back(1);
	l.push_back(1);
	l.push_back(4);
	l.push_back(2);
	l.push_back(2);

	l.remove(1);

	for (auto e : l)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
}
```

![image-20241029150824375](https://img.mdwind.online/md/202410291508472.png)

`remove_if`也涉及到仿函数，所以先不说。

#### 转移

`splice`【拼接】可以在`lists`之间转移元素。

```cpp
void using4()
{
	std::list<int> list1, list2;
	list1.push_back(1);
	list1.push_back(2);
	list1.push_back(3);
	list1.push_back(4);
	list1.push_back(5);

	list2.push_back(10);
	list2.push_back(20);
	list2.push_back(30);
	list2.push_back(40);
	list2.push_back(50);

	// 把单个元素转移
	list1.splice(++list1.begin(), list2, ++list2.begin());
	std::cout << "list1->";
	for (auto e : list1)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
	std::cout << "list2->";
	for (auto e : list2)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;

	// 转移区间
	list1.splice(++list1.begin(), list2, ++list2.begin(), --list2.end());
	std::cout << "list1->";
	for (auto e : list1)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
	std::cout << "list2->";
	for (auto e : list2)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;

	// 转移全部元素
	list1.splice(++list1.begin(), list2);
	std::cout << "list1->";
	for (auto e : list1)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
	std::cout << "list2->";
	for (auto e : list2)
	{
		std::cout << e << " ";
	}
	std::cout << std::endl;
}
```

![image-20241029152658676](https://img.mdwind.online/md/202410291526734.png)





```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

std::ostream& operator<<(std::ostream& out, const list<int>& obj) {
    for (auto e : obj) {
        out << e << " ";
    }
    out << std::endl;
    return out;
}

int main() {
    list<int> l1{1, 2, 3, 4, 5};
    list<int> l2{10, 20, 30, 40, 50};

    l1.splice(++l1.begin(), l2, ++l2.begin());
    std::cout << "list1# ";
    std::cout << l1;
    std::cout << "list2# ";
    std::cout << l2;

    l1.splice(++l1.begin(), l2, ++l2.begin(), --l2.end());
    std::cout << "list1# ";
    std::cout << l1;
    std::cout << "list2# ";
    std::cout << l2;

    l1.splice(++l1.begin(), l2);
    std::cout << "list1# ";
    std::cout << l1;
    std::cout << "list2# ";
    std::cout << l2;

    return 0;
}

```



```bash
[wind@ubuntu-asus build]$ ./main-debug
list1# 1 20 2 3 4 5 
list2# 10 30 40 50 
list1# 1 30 40 20 2 3 4 5 
list2# 10 50 
list1# 1 10 50 30 40 20 2 3 4 5 
list2# 
[wind@ubuntu-asus build]$ 

```







## `realization`【实现】

接下来让我们看看源代码，双向链表之前我们已经用C语言实现过，`list`实现重点在迭代器。

节点结构：

![image-20241029171442165](https://img.mdwind.online/md/202410291714654.png)

`list`本体

![image-20241029171718904](https://img.mdwind.online/md/202410291717321.png)

可以看出来，这应该是个带头的链表

![image-20241029181820323](https://img.mdwind.online/md/202410291818767.png)

`_M_node`就是那个头结点，从初始化列表里可以看出来

![image-20241029181954951](https://img.mdwind.online/md/202410291819273.png)

`_M_get_node()`就是通过空间分配器获得一个节点。

-------------

在写之前, 我们先看一看下面的图, 他代表了实现链表的三种思路



![image-20261130215306155](https://img.mdwind.online/img/20261130215306388.png)



前面我们已经知道，双向带头循环链表需要一个哨兵。空表时，哨兵的 `prev` 和 `next` 都指向自己。现在要把这个结构写成 C++，还有一个问题：**这两个指针究竟指向什么？**

最直接的做法，是把元素 `T`、前驱指针和后继指针都放在同一个 `node` 里。哨兵也用 `node`，这样沿着链表走到哪里，手里拿到的都是 `node*`。取元素时，直接访问节点的数据成员就行。问题也出在这里：既然哨兵和数据节点是同一个类型，构造哨兵时就得一起构造它里面的 `T`。假如 `T` 是一个必须传入任务编号才能构造的 `Job`，那么按这种写法，光是创建一个空的 `list<Job>`，就会遇到 `Job` 无法默认构造的问题。

再想一下，哨兵究竟需要哪些成员？它要能接到首尾，还要充当遍历的终点，这两件事只用得上 `prev` 和 `next`。因此，我们可以把这两个指针提出来，组成一个 `link`。**哨兵直接用 `link`，数据节点则把 `link` 作为自己的一个成员**，再另外保存一个 `T`。现在两边仍然能连成一圈，只是箭头的落点变了。比如从哨兵走到第一个数据节点，拿到的是那个节点里 `links` 成员的地址。

这又带来一个问题：沿着 `next` 拿到 `link*` 以后，怎样读到外层节点里的 `T`？我们这版的做法，是在每个数据节点的 `link` 里保存一个 `owner`，让它指回所在的 `node`。沿链遍历用 `prev` 和 `next`，读元素时再通过 `owner` 回到外层。哨兵独立存在，没有所属的数据节点，所以它的 `owner` 是 `nullptr`。

把这个思路再往前推一步，就能接上 Linux 进程管理里的例子。既然链接可以嵌进一个对象，一个对象也可以嵌入**多组链接**。比如，`task_struct` 通过 `tasks` 参与进程链表，又可以通过 `sibling` 挂到父进程的子进程链表上。沿 `tasks.next` 走一步，拿到的是另一个进程描述符里的 `tasks` 成员地址。内核知道外层类型和成员名，就能用 `container_of` 按成员偏移找回整个 `task_struct`。到这里再回头看图，第二行和第三行的箭头其实落在同一种地方：**对象内部的链接成员**。变化的是对象怎样参与链表，以及拿到成员地址以后，怎样找回外层对象。 [Linux 内核链表文档](https://docs.kernel.org/core-api/list.html) · [进程遍历源码](https://github.com/torvalds/linux/blob/master/include/linux/sched/signal.h)



Linux 能按偏移找回进程描述符，是因为这里的外层类型和成员都知道。拿到的是 `task_struct` 里的 `tasks`，内核就按当前构建中这个成员的偏移往回找，无须在每个链接里再存一个指针。

回到我们要写的 `list<T>`，情况就不同了。`T` 由使用者传进来。即使我们把 `links` 放在 `node` 的第一个成员位置，C++ 也没有保证对任意 `T` 都能把 `link*` 直接转回 `node*`。在自己的机器上试了几个类型都能跑，只能说明这几个例子在当前构建里恰好能用。所以我们给 `link` 多存一个 `owner`，用一个指针的空间换来直接取回外层节点的办法。

跨机器传数据时，也要先问一句：对面的程序知道这些字节该怎么解释吗？例如，两边可能采用不同的字节序，结构体成员之间也可能有不同的填充。我们通常会约定传哪些字段、每个字段占几个字节、按什么顺序编码，再由接收方按约定还原数据。内核里的成员偏移依赖当前程序知道对象怎样布局，通信协议则需要两边事先约定字节的含义。





说多了, 接下来写节点了





```cpp
#pragma once

#include <utility>

namespace wind {
// 前置说明 使得 link 可以使用 node 的指针
template <class T>
struct node;

template <class T>
struct link {
    link<T>* prev = nullptr;
    link<T>* next = nullptr;
    node<T>* owner = nullptr;
};

template <class T>
struct node {
    link<T> links{nullptr, nullptr, this};
    T value;

    node(const T& value) : value(value) {}
    node(T&& value) : value(std::move(value)) {}
    node(const node&) = delete;
    node(node&&) = delete;
    node& operator=(const node&) = delete;
    node& operator=(node&&) = delete;
};
}  // namespace wind

```





这段代码可以用，但写到这里，我自己觉得有点别扭。`node<T>` 写成模板很自然，因为它要存一个 `T`。可 `prev` 和 `next` 只是接线，本来跟 `T` 没什么关系。现在为了让 `owner` 指回外层节点，并且保留 `node<T>*` 这个类型，我们又把 `link` 也写成了模板。绕了一圈，原本只负责接线的东西也得知道元素是什么类型。

我原本打算到后面的章节再讲继承。不过重新看了一下，这里只需要用到继承的一小部分，用它把节点结构写清楚，我觉得可以接受。我们先让数据节点继承链接类型：

```cpp
struct link {
    link* prev = nullptr;
    link* next = nullptr;
};

template <class T>
struct node : public link {
    T value;

    explicit node(const T& value) : value(value) {}
    explicit node(T&& value) : value(std::move(value)) {}
};
```

一个 `node<T>` 对象里面有一个 `link` **基类子对象**。所以接链时，可以直接把 `node<T>*` 交给 `link*`，它会指向这个链接部分。等迭代器要读取元素时，如果我们已经知道当前位置是某个 `node<T>` 的链接部分，就可以用 `static_cast<node<T>*>(current)` 回到完整节点。换成引用也是同样的道理：`node<T>&` 能绑定到 `link&`，而 `static_cast<node<T>&>` 要求这个 `link&` 确实引用着 `node<T>` 的基类部分。 [C++ 工作草案 `static_cast`](https://eel.is/c++draft/expr.static.cast)

这里要特别留意哨兵。哨兵本身就是一个独立的 `link`，外面没有套着 `node<T>`，所以走到它时只能把它当作遍历终点。这样一来，**遍历始终只用 `link\*`，取值才回到 `node<T>`**。`link` 可以保持为普通类型，`owner` 也就可以去掉了。



我在节点的构造函数前加上 `explicit`，是为了主动禁止编译器把一个元素值自动转换成节点。比如，传进去一个整数，如果接口需要的是节点，编译器就会报错。确实要创建节点时，我们就明确写出 `node<int>{42}`。这样，哪里只是传值、哪里会创建节点，从调用处就能看出来，也更不容易误用。





关于 `list` 本身对于 T 的约束, 目前在我们的实现中是这样的: 他必须是对象, 这个应该好理解, 比如什么 void , 引用, 或者函数类型本身就不应该参与匹配, 接下来他不能使原生数组--因为C++需要兼容C, 所有有所谓的原生数组, 比如 `int arr[5]`, 问题在于这些原生数组们是不支持直接赋值, 拷贝, 等一些对象所都具备的特性的--而这些特性又是写数据结构必须用到的



不过, 如果看标准库的话, 他们还多了两个约束:  这两个约束都主要是因为空间配置器而写的, 一是不能加 const, 这是因为早期空间配置器有个叫作 `address` 的两个重载函数, 专门用来取地址, 一个重载函数的参数类型是 `T&`, 另一个是 `const T&`, 问题在于, 如果 T 本身就带 const(我们假设T就是 const type), 多余的 const 会被消去, 因而不管是 `T&`, 又或者 `const T&`, 最后得到的都是 `const type&`, 那就构不成重载了, 这就很奇怪, 标准微软会当时有两个选择, 1是专门写一个针对于 T = const type的特化  2. 就直接把 const 排除空间配置器的模板类型参数中, 显然他们选了后者, 原因也比较清晰: 就一般逻辑而言, 容器中的元素可以重新赋值是很正常的, 没必要特意搞一个 const 特化, 不过后来, `address`这个重载函数被舍弃了, 所以实际上也是可以加 const 了, 但是不加 const 的这种约束, 被作为一种习惯, 被保留了下来.



另一个约束是不加 `volatile`, `volatile`是什么:   平时我们在代码里连续读两次同一个变量，编译器不一定会生成两次读取。如果它能判断两次读取之间这个值没变，就可以直接沿用第一次读到的结果。



但对于下面的这份代码来说, 其中的循环只是检查标记位, 并没有进行写, 如果不加上 `volatile`, 由于初始是 false, 他在局部上有看不出来标记位会被改写, 因此, 无论是出于分级缓存还是编译器优化的考虑, 循环条件就会被视为恒真, 从而一直循环, 当然, 实际的终端代码, 比这要复杂得多, 这里只是稍微写一下帮助理解



```cpp 
volatile bool interrupt_flag = false;

// 中断处理程序：由平台的中断机制调用
void interrupt_handler() {
    interrupt_flag = true;
}

int main() {
    // 等待中断发生
    while (!interrupt_flag) {
        // 持续检查标志位
    }

    // 中断发生后，继续执行后续代码
}
```



**以后讲到 Linux 的中断时，我们会遇到这样的情况。** 一段代码执行到一半，处理器可以暂停它，转去执行中断处理程序。如果中断处理程序更新了一个标志位，原来的代码恢复执行后，再读这个标志位就可能读到新值。硬件状态寄存器也是类似的情况，程序没有写它，设备却可能已经更新了它。



这时候，`volatile` 就是在告诉编译器：**我在这里写了一次读取，这次读取本身就有意义，要保留下来。** 写入也是一样。比如向设备寄存器写入一条命令，即使后面的代码再也没有读取这个寄存器，设备也可能根据这次写入执行操作。







和 vector 类似, 我们先写类型接口



```cpp
template <class T, class Alloc = wind::allocator<T>>
    requires(std::is_object_v<T> && !std::is_array_v<T>)
class list {
   public:
    using value_type = T;
    using allocator_type = Alloc;

   private:
    using allocator_traits_type = wind::allocator_traits<allocator_type>;
    using node_type = wind::node<value_type>;
    using link_type = wind::link;
    using node_allocator_type = typename allocator_traits_type::template rebind_alloc<node_type>;
    using node_allocator_traits_type =
        typename allocator_traits_type::template rebind_traits<node_type>;
    using self_type = list<value_type, allocator_type>;

    static_assert(std::is_same_v<value_type, typename allocator_traits_type::value_type>,
                  "wind::list: allocator_traits value_type must match T");

   public:
    using reference = value_type&;
    using const_reference = const value_type&;
    using pointer = typename allocator_traits_type::pointer;
    using const_pointer = typename allocator_traits_type::const_pointer;
    using difference_type = typename allocator_traits_type::difference_type;
    using size_type = typename allocator_traits_type::size_type;
    
    private:
    link_type _head;
    size_type _size = 0;
    node_allocator_type _alloc;
};
```



和之前的 vector 基本类似. 不过有两大不同:



首先可以看到, list 还有一个重绑定的环节(rebind), 尽管我们要存储的数据实际上只有 T , 但是为了能维护好各个 T 之间的关系, 使得他们具有链表结构, 我们需要把 T 放到节点里, 所以实际上对于 T 的管理是通过对于节点进行管理而简洁完成的, 为了避免再通过常规接口实例化的后 节点空间配置器及其适配器 与 T 不相容, 因此我们这里使用了原先 T 适配器提供的重绑定接口, 他可以尽可能保留原先 T 空间配置器以及适配器的种种参数, 尽力确保他们之间能兼容.



还有一点, 这里我们还没写迭代器, 链表不像 vector , 他的迭代器需要另外专门实现







接下来我们来确定 list 的私有成员变量, 在这里, 我们准备了三个: 哨兵位本身, 有效元素个数, 节点空间配置器.  从理论上来说, 我们对于有效元素个数的查询, 是通过遍历节点的方式实现的, 但实际上, C++20 规定 size 接口应该具有常数的时间复杂度, 因此, 在这里, 我们专门准备一个对应的私有成员变量, 当然, 像之前那样, 实际上第一次模拟实现, 为了方便一些, 完全可以不用配置器这一套, 那样的话, 就不需要空间配置器对象了















### 接口的实现顺序

在实现 `vector` 时，我们曾经想先写指定位置的 `insert`，再用它带出其他接口。后来写到 `resize` 才发现，增长时的默认构造和填充值构造本来可以先分别理清。这次写 `list`，我们先让空表和首尾操作跑通，再处理大小调整，最后把插入和删除扩展到任意位置。

| 顺序 | 公开接口                                                     | 实现思路                                                     |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1    | `list()`、`list(const Alloc&)`、`empty()`、`size()`、`max_size()`、`get_allocator()` | 先建立空表，再通过公开接口观察链表的状态和所用的配置器。     |
| 2    | `~list()`、`clear()`、`emplace_back(args...)`、`pop_back()`  | 先走通一条最短的路径。创建空表，从尾部加入一个元素，再删掉它，确认链表能回到空表。 |
| 3    | `front()`、`back()`、`push_back(value)`、`emplace_front(args...)`、`push_front(value)`、`pop_front()` | 尾部操作跑通后，再补齐首尾访问和头部增删。`push_front` 和 `push_back` 都分别提供左值和右值重载。 |
| 4    | `resize(n)`、`resize(n, value)`                              | 两个版本在缩小时都从尾部删除元素。增长时，前者无参构造新元素，后者用 `value` 构造新元素。 |
| 5    | `begin()`、`end()`、`cbegin()`、`cend()`，再到 `rbegin()`、`rend()`、`crbegin()`、`crend()` | 从这里开始实现普通和常量双向迭代器。先确定从 `begin()` 到 `end()` 怎样遍历，再补上反向遍历。 |
| 6    | `emplace(pos, args...)`、`insert(pos, value)`、`erase(pos)`  | 有了迭代器，就可以指定操作位置。先处理单个元素，并确认 `erase(pos)` 返回被删元素原来的后继位置。 |
| 7    | `insert(pos, count, value)`、`insert(pos, first, last)`、`insert(pos, {…})`、`erase(first, last)` | 单元素版本跑通后，再把插入和删除扩展到多个元素。             |
| 8    | `list(n)`、`list(n, value)`、`list(first, last)`、`list({…})` | 大小调整和区间操作已经有了，再来处理构造时一次放入多个元素。带配置器参数的版本也在这里一起考虑。 |
| 9    | 拷贝构造、拷贝赋值、`assign(count, value)`、`assign(first, last)`、`assign({…})`、初始化列表赋值 | 先看怎样从已有序列构造一条新链表，再看怎样替换一条已有链表的内容。 |
| 10   | `swap()`、移动构造、移动赋值                                 | 这几项都涉及整条链的转移。实现时要一起考虑配置器，以及转移之后首尾节点应该接到哪个哨兵上。 |
| 11   | `remove()`、`remove_if()`、`unique()`、`reverse()`           | 遍历和删除已经能用了，接下来就可以处理按值删除、按条件删除、去除相邻重复元素和反转链表。 |
| 12   | `splice()`、`merge()`、`sort()`                              | 先看怎样转移节点，再看怎样把两条有序链表归并起来。如果排序也采用归并思路，就可以沿着这条线继续推导。 |

先做到 `resize`，我们就能在引入迭代器之前检查空表、单元素链表以及增长和缩小的行为。等这些情况都跑通，再用迭代器把操作位置从首尾扩展到链表中的任意位置。



另外, 要注意的是, 上表中的一些接口, 可能会出于某些原因, 比如有类似接口可以替代其功能, 又或者实现逻辑类似, 还有涉及到之后说的一些东西, 比如 emplace 基于完美转发的原地构造什么的, 那我们可能就会有意略过. 另外, 这些公开接口背后可能也存在对应的起着辅助作用的私有接口, 我们遇到再具体去说





接下来我们写那两个最开始的 list 接口, 不过在此之前, 我们先去补一下 link 的成员函数, 我们可以用左值的形式返回, 从而让对于 prev 和 next 的读写更加形象



```cpp
class link {
   public:
    link*& prev() noexcept {
        return _prev;
    }
    link*& next() noexcept {
        return _next;
    }

    const link* prev() const noexcept {
        return _prev;
    }
    const link* next() const noexcept {
        return _next;
    }

   private:
    link* _prev = nullptr;
    link* _next = nullptr;
};
```





在修改完 link 之后， 我们写两个基本的构造函数， 一个是指定空间配置器的， 另一个是默认无参构造



```cpp
 explicit list(const allocator_type& alloc) : _alloc(alloc) {
        _head.prev() = &_head;
        _head.next() = &_head;
    }

    list() : list(allocator_type{}) {}
```





我们这里对于无参的默认构造函数实际上采用委托构造模式， 直接复用指定空间配置器的版本.... 当然这里的空间配置器实际上并不重要， 不过有关空间配置器的还有一个问题， 这个问题你们实际上不需要管， 但我要说一下， 否则代码看起来可能会非常怪异： 我们可以想到， 尽管我们之前写了 T 的空间配置器类型， 但实际上， 我们对于 T 的管理都是通过管理节点来间接进行的（从私有成员上也能看出来）.... 所以我们实际上使用的空间配置器应该是 `node_allocator_type`， 但我们这里输入的实际上还是 `allocator_type`， 这并非是我们的代码出现了差错， 同样的， 为了让 T 和节点的空间配置器能够相互兼容， 在构造节点的空间配置器对象时， 我们可能也需要依赖于原有的 T 空间配置器对象的内部状态， 因此除了重绑定这种类型方面的之外， 空间配置器实际上还支持一种特殊的构造函数--跨类型转换构造函数



```cpp
template <class U>
        requires(!std::same_as<T, U>)
    allocator(const allocator<U>&) noexcept {}

```

不过我这个空间配置器是基于标准库的无状态空间配置器模拟实现的， 所以这里我并没有利用输入的另一个类型实例中的某些私有状态， 但如果是有状态的， 比如什么内存池， 他就可能会用到这个输入对象的私有成员， 从而确保他们之间能相互兼容。



在处理完私有成员之后， 我们让当前的空链表处于 head 自指的状态



然后我们依据之前的规划再写一些小东西



```cpp
   size_type size() const noexcept {
        return _size;
    }

    [[nodiscard]] bool empty() const noexcept {
        return size() == 0;
    }

    size_type max_size() const noexcept {
        return node_allocator_traits_type::max_size(_alloc);
    }

    allocator_type get_allocator() const noexcept {
        return allocator_type(_alloc);
    }
```



当然我们这里写的比较规范-- 我们有不抛异常保证（noexcept）， 还有 `[[nodiscard]]`（这是给编译器看的， 意思是建议编译器对于用户不接受返回值的行为进行警告： 容器空不空还是挺重要的， 他会让执行逻辑走到不同的分支， 所以从逻辑上来说， 既然你调用了 empty, 理论上就应该注意他的返回值， 注意容器有没有空）,但对于初学者来说， 这属于锦上添花的部分， 并不是一定要在意的

 const 倒不能省， 从逻辑上来说， 这些都是读操作， 所以 const 很正常， 从实际使用来说， 不给 const ， const 对象调用不了他们。



后两个接口倒可以发散发散。 这里的 max_size 写法我们应该再 vector 那里做过， 首先对于最大容量的硬性限制是 C/C++ 的特性或者在某些场景称之为“缺陷”， 类型是具有范围的， 不管怎么样， 空间配置器需要确保这个输入的请求参数不会再空间配置器具体的函数逻辑中溢出， 另一个限制则是可能是那些有状态空间配置器的状态所限制的， 尽管不知道具体是为什么， 但是这个内存池可能只能放得下100个元素， 那这里我们当然要尊重他的限制， 这里我们调用的是适配器的静态方法， 适配器顾名思义， 是用来适配的， 他可能会直接复用空间配置器的最大数目接口（如果有的话）， 实在没有他就当作默认， 也就是默认的硬性限制， 这个类型中的最大值。

不过和 vector 一样， 这里的最大数目， 实际上没有多少参考价值。 因为还需要考虑的是当前运行平台的实际情况， 他到底还有多少资源可以供我们支配， 



 对于 get_allocator 来说， 返回的是 T 的空间配置器对象， 采用的仍旧是跨类型转换构造函数， 不过和之前的方向是逆着的。



接下来我打算写两个私有的方法， 他们分别负责构造出一个指定 T 构造参数的节点， 以及释放指定的节点， 不考虑链接属性



```cpp
 private:
    template <class... Args>
    node_type* create_node(Args&&... args) {
        auto* p = node_allocator_traits_type::allocate(_alloc, 1);

        try {
            node_allocator_traits_type::construct(_alloc, p, std::forward<Args>(args)...);
        } catch (...) {
            // 节点构造失败，只需归还刚申请的存储。
            node_allocator_traits_type::deallocate(_alloc, p, 1);
            throw;
        }

        return p;
    }

    void destroy_node(node_type* p) noexcept {
        // 调用方已经摘链。这里先销毁节点，再归还存储。
        node_allocator_traits_type::destroy(_alloc, p);
        node_allocator_traits_type::deallocate(_alloc, p, 1);
    }
```



为了防止你们看不懂 create_node 的完美转发， 我这里再写一下不用完美转发的平替写法， 主要是两个方面， 一个是对于 T 的无参默认构造， 一个是拷贝构造... 完美转发的右值属性同样的， 因为没说， 我们也略过。 



```cpp
node_type* create_node()
{
    auto* p = node_allocator_traits_type::allocate(_alloc, 1);

    try {
        // 不传构造参数，调用 node()。
        node_allocator_traits_type::construct(_alloc, p);
    } catch (...) {
        node_allocator_traits_type::deallocate(_alloc, p, 1);
        throw;
    }

    return p;
}

node_type* create_node(const value_type& value)
{
    auto* p = node_allocator_traits_type::allocate(_alloc, 1);

    try {
        // 传入已有元素，拷贝构造节点里的 _value。
        node_allocator_traits_type::construct(_alloc, p, value);
    } catch (...) {
        node_allocator_traits_type::deallocate(_alloc, p, 1);
        throw;
    }

    return p;
}
```





接下来我们看 emplace_back ， 他其实就是尾插， 但是用了完美转发， 更加灵活 还有 pop_back



```cpp
template <class... Args>
    reference emplace_back(Args&&... args) {
        auto* new_tail = create_node(std::forward<Args>(args)...);
        link_type* old_tail = _head.prev();

        new_tail->prev() = old_tail;
        new_tail->next() = &_head;
        old_tail->next() = new_tail;
        _head.prev() = new_tail;
        ++_size;

        return new_tail->_value;
    }

    void pop_back() noexcept {
        if (empty()) {
            return;
        }

        auto* old_tail = static_cast<node_type*>(_head.prev());
        link_type* new_tail = old_tail->prev();

        new_tail->next() = &_head;
        _head.prev() = new_tail;
        --_size;

        destroy_node(old_tail);
    }
```





![尾插操作：有元素时插入新尾节点与空表插入第一个节点](https://img.mdwind.online/img/20261203165256666.png)



显然， 插入一个节点的逻辑是非常自然的， 找到那个位置的前一个节点， 与后一个节点， 前一个节点后面连着新节点， 后一个节点前向链接新节点， 然后再把新节点的双向链接分别连接到前后两个节点。这里我们或许就能体会到哨兵位的作用，他给链表提供了一个稳定的基本结构， 使得我们的非常自然的想法也能应对于边界情况， 对于插入来说， 就是之前没有节点， 然后我们插入一个新节点， 自然逻辑也可以适用， 如果没有哨兵位， 我们就需要对边界条件进行特判， 逻辑会更加繁琐， 代码也不优雅。









![尾删操作：删除普通尾节点与删除唯一节点后恢复空表](https://img.mdwind.online/img/20261203165256667.png)





对于节点删除来说， 那就是找到这个节点的前向节点和后向节点，把他们连起来， 把中间节点释放掉。对了， 对于继承来说， 子类转为基类是完全受继承机制本身保证的， 可以直接隐形类型转换， 不过反过来需要确认那个地址或者引用真的是子类对象的地址， 按道理来说应该用 `dynamic_cast`， 在一定情况下， 该操作符会利用子类和基类之间的多态性来判断具体是什么类型， 只有真正的， 本身就是子类对象的索引， 才能把基类索引转成子类索引， （这是之后要学的）， 不过这里我们可以确认这里就是子类的节点索引， 所以我们就用 static_cast 了， 他不会进行额外的检查， 直接类型转换。





然后再考虑一下 clear, 值得注意的是， 不同容器中的 clear 可能具有不同的含义， 对于 vector  来说就是将申请的那份连续的从空间配置器申请出来的空间， 上的对象给析构掉， 但依旧保留那个空间本身。 而对于 list 来说， 显然就不一样了， 显然, 他应该是让所有节点都 pop 出去.



```cpp
  void clear() noexcept {
        while (!empty()) {
            pop_back();
        }
    }
```



这样的话, 析构其实就直接调用清理就可以了

```cpp
 void clear() noexcept {
        while (!empty()) {
            pop_back();
        }
    }

    ~list() {
        clear();
    }
```



对于开头的插入和删除, 还是相同的逻辑



```cpp
 template <class... Args>
    reference emplace_front(Args&&... args) {
        auto* new_front = create_node(std::forward<Args>(args)...);
        link_type* old_front = _head.next();

        new_front->prev() = &_head;
        new_front->next() = old_front;
        old_front->prev() = new_front;
        _head.next() = new_front;
        ++_size;

        return new_front->_value;
    }


 void pop_front() noexcept {
        if (empty()) {
            return;
        }

        auto* old_front = static_cast<node_type*>(_head.next());
        link_type* new_front = old_front->next();

        new_front->prev() = &_head;
        _head.next() = new_front;
        --_size;

        destroy_node(old_front);
    }
```



有关首尾的引用也是直接写

```cpp
  reference front() {
        if (empty()) {
            throw std::out_of_range("wind::list::front: empty list");
        }
        return static_cast<node_type*>(_head.next())->_value;
    }

    const_reference front() const {
        if (empty()) {
            throw std::out_of_range("wind::list::front: empty list");
        }
        return static_cast<const node_type*>(_head.next())->_value;
    }

    reference back() {
        if (empty()) {
            throw std::out_of_range("wind::list::back: empty list");
        }
        return static_cast<node_type*>(_head.prev())->_value;
    }

    const_reference back() const {
        if (empty()) {
            throw std::out_of_range("wind::list::back: empty list");
        }
        return static_cast<const node_type*>(_head.prev())->_value;
    }

```



当然对于你们来说, 应该写 push_back 和 push_front, emplace 原地构造是说保持所给的构造参数属性, 直接跑到最底下构造对象的地方, 从而避开中间造几个临时拷贝, 最后在使用拷贝构造的情况, push 就是你输入现成的 vaue_type 对象, 然后我在内部调用对应的拷贝构造或者移动构造函数进行构造. 如果写了话, push 系列直接复用 emplace 系列即可





list 没有什么 resize , 上面的表有问题







这样我们就要开始写 迭代器了. 我们知道迭代器有常迭代器和普通迭代器的区别, 但实际上, 他们的实现逻辑和写法都差不多, 只有访问权限有所差异, 们这里采用类模板的方式实现他们, 我们会在外层写一个专门 list_iterator , 有三个模板参数, 其中一个是非类型的布尔值, 省下两个分别是实际的 T 和与之对应的泛型指针. 



在写之前想让我们讨论一下迭代器访问接口的返回值, 我们知道对于原生的指针来说, 有两种对其指向数据的访问方式, 第一种解释简单直接的解引用(*ptr), 第二种则是简洁引用, 是用于那些内部还有可公开访问成员的类型, 比如结构体, 假如有个结构体拥有 a, b 两个成员, 出了用(\*p).a 的方式来访问, 其实还可以通过 p->a 的方式来访问. 这意味着对于迭代器的访问接口, 我们要实现两种访问重载, 一种是operator\* 另一种是 operator->    , 然后, 再想一下, 对于原生指针解引用出来的是可以被赋值或者说修改的, 所以 opertaor\* 返回的是引用, 接下来的问题是operator-> 应该返回什么

这里最大的问题是, 对于一个 T 来说, 我们也不知道, 其内部有没有可以公开访问的成员, 如果有又有多少, 成员叫作什么.为此, C++ 做出了特别的规定, opertoar-> 应该返回 T 的指针: 若T是结构体 {int a, int b;}, 对于 iterator->a 实际上会被编译器转变为 iterator.operator->()->a 的形式, 其中 iterator.operator() 会返回 T 的指针(当然这个指针有可能是自定义的, 但即使是自定义指针, 在当初实现T 的时候, 肯定也为这个自定义指针设计好了对应的-> 重载), 这样就可以拿到 a 了. 另外,等会实现我们还可以看到, 由于 node 是 link 的子类, 必须确保原来的指针就是 node , 才能将这个指针从link 向下转移到 node, 为了明确目目标类型, 我们还需要推出对应的节点指针类型.



我稍微看了一下标准库对于迭代器的实现思路, 他们也是在外部独立实现一个模板 iterator, 但他们只有两个模板参数, 分别是引用类型和指针类型, 他们直接通过修改输入模板的参数类型来控制模板的访问接口权限. 但我们这里为什么非要上三个模板参数? 这是因为标准库的 T 是不能携带 CV 双属性的, 这个我们在刚开始讨论 list T 的模板约束就已经说过了, 但我们这里可以携带



不过这随之而来带来了新的问题,对于标准库来说, 因为一开始就拒绝了 CV 这两个属性, 所以他们的 T 是纯净的, 我们举个例子, 比如用的就是 int , 那么再对迭代器模板实例化的过程中, 对于常迭代器使用 const int* 参数, 我们可以很容易分辨出来, 这个 const int* 中的 const 是在表示这是个常迭代器, 所以只能读访问, 不能写操作, 但对于我们的实现来说, 由于一开始没有拒绝 CV , 所以如果仍旧采用两个模板参数的方式, 我们就分不清, 这个输入的 const int* 到底是普通迭代器, 只是 T 是 const int , 还是是长迭代器, 原来的类型是 int , 为什么我这么在意原来的类型是什么? 这是因为公开初始类型是迭代器要负责提供的类型接口, 尽管实际上迭代器内部用不到, 但是迭代器的用户可能在外部需要这些类型.

所以此处我们采用了三个模板参数. 



![image-20261204134312639](https://img.mdwind.online/img/20261204134312819.png)





接下来我们看具体实现要注意的语法点, 或者操作



```cpp
namespace detail {
template <bool IsConst, class T, class VoidPtr>
class list_iterator {
   private:
    using access_type = std::conditional_t<IsConst, const T, T>;
    using node_type = wind::node<T>;
    using link_pointer = std::conditional_t<IsConst, const wind::link*, wind::link*>;
    using node_pointer = std::conditional_t<IsConst, const node_type*, node_type*>;

   public:
    using iterator_category = std::bidirectional_iterator_tag;
    using value_type = T;
    using difference_type = typename std::pointer_traits<VoidPtr>::difference_type;
    using reference = access_type&;
    using pointer = typename std::pointer_traits<VoidPtr>::template rebind<access_type>;

   private:
    link_pointer _current = nullptr;
};
}  // namespace detail
```



首先我们需要认识 std::conditional_t , 他是C++ 中的类型选择器, 第一个参数的布尔值为真, 返回第二个参数类型, 否则返回第三个参数类型. 对于访问类型的确定, 如果 IsConst 为真, 那么自然就是 const T , 否则就是 T , T本身带有 const 也没什么 , const const int 会被自动谁被 const int .

对于节点类型, 主要是为了之后确定节点指针类型而服务的, 由于 T 就是 list 的 T , 所以 就直接拿 node 实例化即可.

link 的指针类型是为了私有成员类型而服务的. 如果是常量迭代器, 在指针左边加 const , 表示指针指向内容只读, 但是指针本身的值可变

节点的指针类型是为了之后写访问接口时提供转换的目标类型, 能把 link 转成 node, 从而范围其中的 value

接下来是那些公开的类型接口, 对于`iterator_category`, 与其说是类型, 说是标签其实更好, 该标签是为了向外界说明自己到底是何种迭代器, 这里就是双向迭代器, 必然支持 ++ -- 操作. value_type 就是原来list 中使用的 T , 主要用途也是给使用者取用的, 迭代器内部实际上不用这个类型.  difference_type 直接用泛型指针的适配器取出, 引用就是正常的对于访问类型的引用, 而访问类型自己自带了 const (如果有的话), 所以其即可以是普通引用, 也可以是常引用.   对于范围用的指针, 用指针适配器进行重绑定, 重绑定就是把原来的那个类型换成范围类型, 而是对于自定义指针也适用, 比如一个例子, 如果泛型指针是 void* , 访问类型是 const int , 重绑定之后就是 const int* , 如果访问类型是 int , 那么重绑定之后就是int* 



迭代器的成员是一个 link 指针, 除非这个迭代器是个 end(或者是空的), 否则迭代器都指向有效节点中的 link , 可以向下转化成 node , 这样就可以访问节点中的 value 了.



接下来是构造函数, 这里我们准备了三个构造函数: 默认无参构造, 有参构造以及跨类型构造



```cpp
list_iterator() noexcept = default;

    explicit list_iterator(link_pointer current) noexcept : _current(current) {}

  link_pointer base() const noexcept {
        return _current;
    }

    template <bool OtherIsConst>
        requires(IsConst && !OtherIsConst)
    list_iterator(const list_iterator<OtherIsConst, T, VoidPtr>& other) noexcept
        : _current(other.base()) {}

```



这里或许需要说一说跨类型构造: 这个跨类型构造的目的其实很简单, 就是提供普通迭代器到常迭代器的类型转换方式. 我们可以看一个模板约束, 只有自己的`IsConst` 为真, 也就是自己是常迭代器, 而对方是同一个 T 及泛型指针的 `IsConst`假(普通迭代器). 普通迭代器到长迭代器的逻辑完全不存在问题, 只是访问权限进一步缩小了而已, 而对于常规迭代器是不能由常迭代器转换过来的, 我们必须要记住, 在通常情况下, 权限可以缩小, 但不能被放大, 当为普通迭代器时, 第一个约束就是假, 导致这个接口和不存在差不多--因为没有人能命中他们.



接下来是访问接口



```cpp
 reference operator*() const noexcept {
        // 解引用的前提是当前位置指向有效数据节点。
        return static_cast<node_pointer>(_current)->_value;
    }

    pointer operator->() const {
        return std::pointer_traits<pointer>::pointer_to(operator*());
    }
```





注意了, 不要把 函数的 const 和访问的 const 弄混了, 访问的 const 是说迭代器指向的对象是不可变的, 和 value 的访问是否是 const 没有关系, 这里如果`IsConst` 为真, node_pointer 就是 const node\<T>, 从该指针取出的 _value , 自然匹配对应的 const T&,普通迭代器也能正常适应.



对于 operator-> 来说, 反正最后要返回的是 _value 的指针, 而上面的接口返回了其引用, 因此我们利用对应的指针适配器中的pointer_to 返回括号中引用对象的指针.



接下来是有关迭代的 ++ -- 接口



```cpp
  list_iterator& operator++() noexcept {
        _current = _current->next();
        return *this;
    }

    list_iterator operator++(int) noexcept {
        auto previous = *this;
        ++*this;
        return previous;
    }

    list_iterator& operator--() noexcept {
        _current = _current->prev();
        return *this;
    }

    list_iterator operator--(int) noexcept {
        auto previous = *this;
        --*this;
        return previous;
    }
```



其实没什么好说的, 我们直接复用 prev 和 next 就能向后或者向前走了





对于等于来说, 尽管感觉没什么必要, 但是, 我也支持长迭代器和普通迭代器去比较



```cpp
  template <bool OtherIsConst>
    bool operator==(const list_iterator<OtherIsConst, T, VoidPtr>& other) const noexcept {
        return _current == other.base();
    }
```





然后 list 内部直接使用就可以了



![image-20261205125627200](https://img.mdwind.online/img/20261205125627400.png)



当然, 我之前好像没有提供泛型指针, 这样没关系, 还是从适配器里面直接取就行了. 另外我还加了一个右值类型



之后再加上这些迭代器接口



```cpp
 iterator begin() noexcept {
        return iterator(_head.next());
    }

    const_iterator begin() const noexcept {
        return const_iterator(_head.next());
    }

    const_iterator cbegin() const noexcept {
        return begin();
    }

    iterator end() noexcept {
        return iterator(&_head);
    }

    const_iterator end() const noexcept {
        return const_iterator(&_head);
    }

    const_iterator cend() const noexcept {
        return end();
    }
```





接着我们去写在指定位置插入, 其实也没什么难度, 逻辑其实和尾插头插什么的差不多, 我这里仍旧使用原地插入 emplace



```cpp
 template <class... Args>
    iterator emplace(const_iterator position, Args&&... args) {
        auto new_node = create_node(std::forward<Args>(args)...);

        auto pos = const_cast<link_type*>(position.base());
        link_type* prev = pos->prev();

        new_node->prev() = prev;
        new_node->next() = pos;

        prev->next() = new_node;
        pos->prev() = new_node;
        ++_size;

        return iterator(new_node);
    }
```



整体逻辑并不复杂, 唯一需要注意的是语法点: 由于传入的是 const_iterator 他取出的 link_type* 也是带有 const 的, 所以要去除 const, 否则我们没办法改 link_type 的那两个成员.   不过对于初学者来说, 只要把单元素的拷贝插入写了就行了  `insert(const_iterator pos, const_reference val)`



![image-20261205121637307](https://img.mdwind.online/img/20261205121637521.png)



删除其实也是那么一回事



```cpp
 iterator erase(const_iterator position) {
        auto* pos = const_cast<link_type*>(position.base());
        link_type* prev = pos->prev();
        link_type* next = pos->next();

        prev->next() = next;
        next->prev() = prev;
        --_size;

        destroy_node(static_cast<node_type*>(pos));
        return iterator(next);
    }
```



![image-20261205130655251](https://img.mdwind.online/img/20261205130655418.png)





接下来去写原表中的第七层, 其实应该是第6层, 因为没有 resize 那一层





我这里写了 emplace , 对于左右值都适用, 所以直接复用



```cpp
  iterator insert(const_iterator position, const_reference val) {
        return emplace(position, val);
    }

    iterator insert(const_iterator position, rvalue_reference val) {
        return emplace(position, std::forward<rvalue_reference>(val));
    }

```





接下来是多个元素的插入, 有相同的, 也有可能不相同的迭代器区间, 这里我们就不判断区间是否自引用了--就目前的结构来说, 是判断不了的



```cpp
iterator insert(const_iterator position, size_type n, const_reference val) {
        if (n == 0) {
            return iterator(const_cast<link_type*>(position.base()));
        }

        auto first_inserted = emplace(position, val);
        for (size_type i = 1; i < n; ++i) {
            emplace(position, val);
        }
        return first_inserted;
    }
```



注意我们要返回的是被插入的第一个元素的位置, 当然如果没有就直接照旧返回



对于迭代器区间来说, 要注意的一点是不要把插入顺序弄颠倒了, 我们每次都是在原来的 pos 前面进行插入, 注意约束, 输入迭代器只保证能够读一次(有的迭代器, 比如流迭代器只能读一次, 读完就没有了(读完的字符被清理出缓冲区了)), 所以我们需要要求它还能进行逻辑比较(== 或!= ), 从而判断终止位`sentinel_for`, 另一个是要求这个迭代器区间中指向的元素可以构造容器里的元素`is_constructible_v`



或者也可以用前向迭代器, 前向迭代器可以确保能进行逻辑比较, 但是前向迭代器也要确保可以重复读, 所以相当于排除那些只能读一次的



```cpp
// 自引用属于 UB
    template <std::input_iterator InputIterator>
         requires std::sentinel_for<InputIterator, InputIterator> &&
             std::is_constructible_v<value_type, std::iter_reference_t<InputIterator>>
    iterator insert(const_iterator position, InputIterator first, InputIterator last) {
        if (first == last) {
            return iterator(const_cast<link_type*>(position.base()));
        }

        auto first_inserted = emplace(position, *first);
        for (++first; first != last; ++first) {
            emplace(position, *first);
        }
        return first_inserted;
    }
```



下面演示如何把区间 `[first, last)` 插到 `position` 前，并返回指向第一个新节点的迭代器。

https://github.com/user-attachments/assets/7c332039-0d2c-43dd-9aa2-5b7ff91e5a76

<video controls preload="metadata" width="760" src="https://img.mdwind.online/img/20261205133148287.mp4"></video>

<p><a href="https://img.mdwind.online/img/20261205133148287.mp4">打开区间插入演示视频（MP4）</a></p>

```cpp
 iterator insert(const_iterator position, std::initializer_list<value_type> il) {
        return insert(position, il.begin(), il.end());
    }
```



对于区间删除来说, 其实我本来的想法是把区间拼接到另一个链表的, 然后这个链表是临时变量, 析构自动释放节点, 但为了之前那张表的层次结构, 我还是复用单元素删除



```cpp
iterator erase(const_iterator first, const_iterator last) {
        while (first != last) {
            first = erase(first);
        }
        return iterator(const_cast<link_type*>(last.base()));
    }
```



接下来补上之前没写的其他构造函数



首先是在链表中插入 n 个无参默认构造数值的节点, 复用 emplace 即可, 或者像无参构造一个对象, 然后进行拷贝插入



```cpp
explicit list(size_type n, const allocator_type& alloc = allocator_type{}) : list(alloc) {
        for (size_type i = 0; i < n; ++i) {
            emplace_back();
        }
    }
```



下一个则是指定了具体的填充对象



```cpp
 list(size_type n, const_reference val, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), n, val);
    }
```



迭代器区间插入依旧是直接复用 insert



```cpp
 template <std::input_iterator InputIterator>
        requires std::sentinel_for<InputIterator, InputIterator> &&
                 std::is_constructible_v<value_type, std::iter_reference_t<InputIterator>>
    list(InputIterator first, InputIterator last, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), first, last);
    }
```



列表初始化还是复用



```cpp
list(std::initializer_list<value_type> il, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), il);
    }
```

对于我来说, 拷贝构造要向对方的构造器索要一个配置器, 当然其实这里找 node 的适配器索要也是可以的, 但是目前的这种写法更加正规: T 的配置器类型是我们对外的统一接口

```cpp
list(const self_type& other)
        : list(
              allocator_traits_type::select_on_container_copy_construction(other.get_allocator())) {
        insert(cbegin(), other.cbegin(), other.cend());
    }
```



如果指定配置器, 那就直接使用



```cpp
 list(const self_type& l, const allocator_type& alloc) : list(alloc) {
        insert(cbegin(), l.cbegin(), l.cend());
    }
```



下面两个是右值的, 目前不用看



这里我们采用的移动策略是移动哨兵位之外的链表, 我们不会直接移动哨兵位, 因为两个链表的哨兵位地址是不同的, 对于第一个有效的节点来说, 如果采用直接移动哨兵位的方法, 哨兵位的next 确实是第一个有效节点, 但是第一个有效节点的 prev 是原来的哨兵位, 对于最后一个节点也是同理的, 当然你可以在此基础上继续改动, 当然, 这种解释的说服力其实不怎么强, 因为下面我们移动首尾两个有效节点的方法还是要分别改他们的 prev 和 next , 不过另一种说法是, 哨兵位是链表的基本结构, 就像我们之前说的那样, 因此从直觉上看, 最好不要动它



```cpp
  list(self_type&& l) noexcept(std::is_nothrow_move_constructible_v<node_allocator_type>)
        : _alloc(std::move(l._alloc)) {
        if (l.empty()) {
            _head.next() = &_head;
            _head.prev() = &_head;
        } else {
            _head.next() = l._head.next();
            _head.prev() = l._head.prev();

            _head.next()->prev() = &_head;
            _head.prev()->next() = &_head;
        }

        _size = std::exchange(l._size, 0);
        l._head.next() = &l._head;
        l._head.prev() = &l._head;
    }
```





明确指定配置器的, 则需要看看他们是否兼容, 兼容直接移动, 不兼容回退到之前的对于单个元素的逐个移动, 我们让迭代器变成移动迭代器, 从而使得其解引用出来是右值



```cpp
list(self_type&& l, const allocator_type& alloc) : list(alloc) {
        if (l.empty()) {
            return;
        }

        if (!(_alloc == l._alloc)) {
            insert(cbegin(), std::make_move_iterator(l.begin()), std::make_move_iterator(l.end()));
            return;
        }

        _head.next() = l._head.next();
        _head.prev() = l._head.prev();

        _head.next()->prev() = &_head;
        _head.prev()->next() = &_head;
        _size = std::exchange(l._size, 0);

        l._head.next() = &l._head;
        l._head.prev() = &l._head;
    }

```



接下来是赋值



拷贝赋值正常写, 反正是拷贝, 如果配置器的传播策略允许, 也更新成对方的配置器



```cpp
self_type& operator=(const self_type& other) {
        if (this == &other) {
            return *this;
        }

        clear();

        if constexpr (allocator_traits_type::propagate_on_container_copy_assignment::value) {
            _alloc = other._alloc;
        }

        insert(cbegin(), other.cbegin(), other.cend());
        return *this;
    }
```





初始化列表没有配置器, 所以肯定是用自己的



```cpp
self_type& operator=(std::initializer_list<value_type> il) {
        clear();

        insert(cbegin(), il);
        return *this;
    }
```



移动赋值就要考虑恒等性, 以及运行相等性, 在极端情况下, 退化为对于元素的逐个移动



```cpp
 self_type& operator=(self_type&& other) {
        if (this == &other) {
            return *this;
        }

        clear();

        if constexpr (allocator_traits_type::propagate_on_container_move_assignment::value) {
            _alloc = std::move(other._alloc);
        } else if (!(_alloc == other._alloc)) {
            insert(cend(), std::make_move_iterator(other.begin()),
                   std::make_move_iterator(other.end()));
            return *this;
        }

        if (other.empty()) {
            return *this;
        }

        _head.next() = other._head.next();
        _head.prev() = other._head.prev();
        _head.next()->prev() = &_head;
        _head.prev()->next() = &_head;
        _size = std::exchange(other._size, 0);

        other._head.next() = &other._head;
        other._head.prev() = &other._head;
        return *this;
    }
```





对于交换而言, 我们依旧是交换 _head 的两个指针域, 实际上, 就是交换中间的有效节点, 之后别忘了进行矫正: 如果是空的, 那么要让 _head 回到循环自指的情况, 对于非空的情况下, 要对首尾有效节点的链接结构进行更新, 更新到现在 哨兵位的地址.



```cpp
 void swap(self_type& other) noexcept(
        allocator_traits_type::propagate_on_container_swap::value ||
        allocator_traits_type::is_always_equal::value) {
        if (this == &other) {
            return;
        }

        if constexpr (allocator_traits_type::propagate_on_container_swap::value) {
            swap(_alloc, other._alloc);
        } else if constexpr (!allocator_traits_type::is_always_equal::value) {
            if (_alloc != other._alloc) {
                throw std::logic_error("Cannot swap lists with unequal allocators");
            }
        }

        std::swap(_head.next(), other._head.next());
        std::swap(_head.prev(), other._head.prev());
        std::swap(_size, other._size);

        auto repair_head = [](self_type& l) {
            if (l.empty()) {
                l._head.next() = &l._head;
                l._head.prev() = &l._head;
            } else {
                l._head.next()->prev() = &l._head;
                l._head.prev()->next() = &l._head;
            }
        };

        repair_head(*this);
        repair_head(other);
    }
```



接下来是 remove



```cpp
template <class Predicate>
        requires std::predicate<Predicate&, const_reference>
    size_type remove_if(Predicate pred) {
        size_type removed = 0;
        auto curr = cbegin();

        while (curr != cend()) {
            auto it = curr++;
            if (std::invoke(pred, *it)) {
                erase(it);
                ++removed;
            }
        }

        return removed;
    }
```



概念 std::predicate 中文一般翻译为 "谓语", 具体来说, 他要求前面的的这个类型的对象是可以被调用的, 并且, 这个调用的参数类型是std::predicate的第二个参数, 而且, 他返回的是一个布尔值, 另外, 我相信, 肯定会有人疑惑为什么在这个约束判断中, Predicate 特意进行了强调, 加了一个 & , 强调其是右值类型, 这是因为这个概念在内部具体是通过检查 std::invoke 是否合法来判断的, 而且这还是一个完美转发过程.. 要保持原来的属性, 所以在进行具体约束检查的时候, 需要依据实际调用 std::invoke 的方式, 在这里 std::invoke(pred, *it) 的第一个参数就是左值, 所以我们对齐进行强调.... 当然其实不这么严谨也是可以的, 但是可能会出现问题: C++11 之后, 成员函数还可以在后面加 &, && 比如 void func() & , 表示对象在 左值情况下才可以调用改成员函数, 后面加 &&  就是在 右值情况下可以调用, 如果不加的话, 就对左右情况不做要求, 都可以调用. 但实际上, 对于仿函数形式的可调用对象来说, 其 operator() 是否可被调用, 按照常理而言, 感觉其实和是不是左右值没有太大关系, 所以这里更多是让代码更加严谨

另一个可能要注意的是 curr 的迭代, 不能在 erase 之后迭代, 因为那时的节点可能已经被删除了, 迭代应该会出问题.



```cpp
 size_type remove(const_reference value) {
        return remove_if([value](const_reference current) { return current == value; });
    }
```



`remove`这里我就用 lambda 表达式, 这也是我们之后才说的可调用对象.  这里要注意的是, 为了避免 value 本身就在链表中, 所以我们故意拷贝了一份, 如果知道 lambda 是怎么用的话, 你就可以看到, 我那里的 value 故意没加 & .





接下来是去重, 我们就用十分直观的思路: 开始准备两个相差一个元素的迭代器, 然后不断循环, 如果相同, 则把后面那个删了, 并且修正为删除后同个逻辑顺序的迭代器, 如果不相同, 落后的迭代器来到后面那个迭代器上面, 然后原来后面的迭代器像初始那样, 再完后迭代一下



```cpp
template <class BinaryPredicate>
        requires std::predicate<BinaryPredicate&, const_reference, const_reference>
    size_type unique(BinaryPredicate binary_pred) {
        if (empty()) {
            return 0;
        }

        size_type removed = 0;
        auto kept = cbegin();
        auto curr = kept;
        ++curr;

        while (curr != cend()) {
            if (std::invoke(binary_pred, *kept, *curr)) {
                curr = erase(curr);
                ++removed;
            } else {
                kept = curr;
                ++curr;
            }
        }

        return removed;
    }
```



不过我还有一个思路, 用数组来表示逻辑, 如下



```cpp
int removeDuplicates(int* nums, int numsSize) {
    int destination = 0;
    int source = 0;
    while (source < numsSize) {
        if (nums[destination] != nums[source]) {
            nums[++destination] = nums[source++];
        }
        else {
            source++;
        }
    }
    return destination + 1;
}
```



不过, 缺陷在于, 如果去重的中途出了什么乱七八糟的问题, 原先有序的序列会变得无序, 而且什么赋值类型,也需要考虑, 到底是移动呢? 还是拷贝? 所以最后考虑不要他了





对于逆序而言, 我们的思路是, 逆序并没有改变邻接关系, 而仅仅是让向后关系发生了颠倒, 所以我们的具体实现方法, 是让每个 link 的 prev 和 next 都直接交换



```cpp
 void reverse() noexcept {
        link_type* curr = &_head;

        do {
            link_type* next = curr->next();
            std::swap(curr->prev(), curr->next());
            curr = next;
        } while (curr != &_head);
    }

```





接下来是拼接, 首先, 我们之前说过, 拼接的来源, 另一个 list 其实左右值区别不大, 那个右值只是方便直接用临时对象的, 这里我们就写左值就行了. 另外, 在写拼接之前, 我们需要注意的是, 拼接的核心思想是直接把节点从原链表中取下来, 在接到当前的链表中, 所以官方文档说不经过任何构造或销毁, 这使得 兵解, 有一个前提条件, 就是来源链表的空间配置器, 必须和目标链表的配置器兼容, 也就是相等, 否则就是未定义行为.



首先来看, 把整个第二方链表插入当前链表的



```cpp
 void splice(const_iterator position, self_type& other) {
        if (this == &other) {
            throw std::logic_error("list::splice cannot transfer a list into itself");
        }

        if (get_allocator() != other.get_allocator()) {
            throw std::logic_error("list::splice requires equal allocators");
        }

        if (other.empty()) {
            return;
        }

        auto* pos = const_cast<link_type*>(position.base());
        link_type* prev = pos->prev();
        link_type* first = other._head.next();
        link_type* last = other._head.prev();

        prev->next() = first;
        first->prev() = prev;
        last->next() = pos;
        pos->prev() = last;

        other._head.next() = &other._head;
        other._head.prev() = &other._head;
        _size += std::exchange(other._size, 0);
    }

    void splice(const_iterator position, self_type&& other) {
        splice(position, other);
    }
```





之后是指定 other 中的一个节点



```cpp
void splice(const_iterator position, self_type& other, const_iterator i) {
        if (this != &other && get_allocator() != other.get_allocator()) {
            throw std::logic_error("list::splice requires equal allocators");
        }

        auto* pos = const_cast<link_type*>(position.base());
        auto* x = const_cast<link_type*>(i.base());
        link_type* next_x = x->next();

        if (pos == x || pos == next_x) {
            return;
        }

        // 从来源链表摘下 x。
        link_type* prev_x = x->prev();
        prev_x->next() = next_x;
        next_x->prev() = prev_x;

        // 把 x 接到 position 前面。
        link_type* prev = pos->prev();
        prev->next() = x;
        x->prev() = prev;
        x->next() = pos;
        pos->prev() = x;

        if (this != &other) {
            ++_size;
            --other._size;
        }
    }

```



需要注意的是, 除了将整个 other 的全部节点都拼接到当前链表, 之外, 其他的拼接其实都允许内部拼接, 也就是 other 其实自己, 只是把自己的某些节点挪个位置. 挪到 pos 之前, 因此我们这里有判断, 当要挪动的节点和目标位置相同或者就在挪动节点就是pos 前面相邻的节点, 那挪不挪都一样, 所以直接结束逻辑



不管 other 是不是自己, 我们都还是先把他取下来, 然后再接回去, 如果不是自己, 再调整一下自身和对方的数目



然后是插入区间, 这个的 other 也可以是自己, 但是插入区间的位置是有要求的: 在 other 就是自身的情况下, 如果 last 就是 pos , 自然没什么必要再挪动: 只是把这个区间从这里拿出来, 然后再返回到原来的位置

这样的话, 如果还要继续挪动, 就意味着 pos 在 [first, last) 之外: 他显然不能使区间中的一员, 为了在 other 不是自己的情况下, 方便最后的 双方 _size 调整, 在取下节点之前, 先数一下, 这里的数数还是带了条件的, 如果 other 就是自己, 就不数了, 省点时间复杂度

之后的步骤还是取下来, 接回去, 如果不是自己, 调整双方个数





```cpp
 void splice(const_iterator position, self_type& other, const_iterator first,
                const_iterator last) {
        const bool same_list = this == &other;
        if (!same_list && get_allocator() != other.get_allocator()) {
            throw std::logic_error("list::splice requires equal allocators");
        }

        if (first == last || (same_list && position == last)) {
            return;
        }

        size_type moved = 0;
        if (!same_list) {
            for (auto it = first; it != last; ++it) {
                ++moved;
            }
        }

        auto* pos = const_cast<link_type*>(position.base());
        auto* first_node = const_cast<link_type*>(first.base());
        auto* after_range = const_cast<link_type*>(last.base());

        link_type* before_range = first_node->prev();
        link_type* last_node = after_range->prev();

        // 摘下 [first, last)，让来源链表的两侧重新相连。
        before_range->next() = after_range;
        after_range->prev() = before_range;

        // 把整段接到 position 前面。
        link_type* before_pos = pos->prev();
        before_pos->next() = first_node;
        first_node->prev() = before_pos;
        last_node->next() = pos;
        pos->prev() = last_node;

        if (!same_list) {
            _size += moved;
            other._size -= moved;
        }
    }
```





归并就那样



```cpp
void merge(self_type& other) {
    merge(other, std::less<value_type>{});
}

template <class Compare>
    requires std::strict_weak_order<Compare&, const_reference, const_reference>
void merge(self_type& other, Compare comp) {
    if (this == &other) {
        return;
    }

    if (get_allocator() != other.get_allocator()) {
        throw std::logic_error("list::merge requires equal allocators");
    }

    auto left = cbegin();
    auto right = other.cbegin();

    while (left != cend() && right != other.cend()) {
        if (std::invoke(comp, *right, *left)) {
            auto node = right++;
            splice(left, other, node);
        } else {
            ++left;
        }
    }

    if (!other.empty()) {
        splice(cend(), other);
    }
}
```





### `merge`：归并两条有序链表

前面写归并排序时，我们已经做过一件事：从两个有序区间的当前位置各取一个值，比较后决定哪一个先放。这里的 `merge` 也是这个过程，只是传进来的两条链表已经有序。之前归并完还要把暂存区里的值写回去，现在我们有了 `splice`，可以直接把右边的节点接到左边该放的位置。[前文：归并排序](https://blog.csdn.net/venti0411/article/details/171434115)

代码里主要注意三处。

1. **比较时把右边放在前面。** 默认用 `std::less<value_type>{}`，所以 `std::invoke(comp, *right, *left)` 为真，表示右边的值应该排在左边前面，这时才把右节点拼过来。两个值相等时先让 `left` 往前走，这样左边原有的节点仍排在右边的等值节点前面。
2. **先移动迭代器，再移动节点。** `auto node = right++;` 把当前节点的位置留给 `node`，让 `right` 先指向来源链表中的下一个节点。等 `splice(left, other, node)` 执行完，`node` 就已经在目标链表里了。要是这时候才从它往后走，走的就是目标链表。
3. **左边走完后，把右边剩下的整段接到尾部。** 我们每次从 `other` 摘的都是它当前的首节点，所以剩下的节点正好构成一条有序的链。直接 `splice(cend(), other)` 就行。右边先走完的话，左边剩下的节点已经在该在的位置。





最后的排序我们还是用归并



以 `[4, 2A, 3, 1, 2B]` 为例，观察链表怎样从单节点区间开始逐轮归并，以及为什么值相等时先取左段的节点能保持稳定性。

<video controls preload="metadata" width="720" src="https://img.mdwind.online/img/20261205230327897.mp4"></video>

[打开图床视频](https://img.mdwind.online/img/20261205230327897.mp4)

https://github.com/user-attachments/assets/5b73ea7a-9d8e-4765-a044-339508b8f7a4

```cpp
void sort() {
    sort(std::less<value_type>{});
}

template <class Compare>
    requires std::strict_weak_order<Compare&, const_reference, const_reference>
void sort(Compare comp) {
    for (size_type width = 1; width < _size;) {
        auto run_begin = cbegin();
        size_type remaining = _size;

        // 剩余节点超过一段的长度，才有右段可归并。
        while (remaining > width) {
            auto left = run_begin;
            auto right = run_begin;

            for (size_type i = 0; i < width; ++i) {
                ++right;
            }

            size_type left_remaining = width;
            size_type right_remaining = std::min(width, remaining - width);
            remaining -= width + right_remaining;

            // 在改链之前，记住下一对有序段的起点。
            auto next_run = right;
            for (size_type i = 0; i < right_remaining; ++i) {
                ++next_run;
            }

            while (left_remaining != 0 && right_remaining != 0) {
                if (std::invoke(comp, *right, *left)) {
                    // 先让 right 前进，再把原节点接到 left 前面。
                    auto node = right++;
                    splice(left, *this, node);
                    --right_remaining;
                } else {
                    // 两边等价时先走左段，保持稳定性。
                    ++left;
                    --left_remaining;
                }
            }

            run_begin = next_run;
        }

        // 本轮已覆盖整条链表，也避免 width 翻倍溢出。
        if (width >= _size - width) {
            break;
        }
        width *= 2;
    }
}
```











好现在我们来写了

首先，我们要先创建一个节点模板。然后，在`list`里通过`typedef`和模板实例化来使用这个节点模板。这样做的好处是，节点结构可以独立于`list`存在，因此这个节点模板也能被其他类似的容器使用。相比之下，内部类的耦合度就太高了。

因为节点模板中的数据需要被`list`访问，所以我们选择用`struct`而不是`class`，这样节点的内容就能完全对外公开。

我们实现的是带头的双向链表，所以每个节点应该包含三个成员：数据、指向上一节点的指针和指向下一节点的指针。接下来，我们还需要定义节点的默认构造函数。考虑到`T`可能不是内置类型，我们的默认值设为`T()`。至于析构函数就不需要写了，因为指针是内置类型，不用我们操心，而`T`有自己的析构函数，也无需考虑。其他成员函数也没有特别需要的。

```cpp
template<class T>
struct __list_node_base {
	T _val;
	__list_node_base<T>* _prev;
	__list_node_base<T>* _next;

	__list_node_base(const T& val = T())
		:_val(val)
		, _prev(nullptr)
		, _next(nullptr)
	{}
};
```

早在C阶段，我们就写过双向链表，所以链表的操作逻辑并不是这次实现的重点，重点在于迭代器。与`vector`不同，`list`的结构决定它不能直接用原生指针来包装成迭代器，而是需要专门为迭代器创建一个类模板（为了适应`list`的模板类型，迭代器也要写成模板）。我们会通过运算符重载，让迭代器表现得像指针一样。

我们的步骤是先在没有迭代器的情况下实现`push_back`，然后写一个普通的迭代器。接着，我们会完善`list`，因为没有常迭代器的情况下，有些地方可能会不太规范。最后，我们再实现常迭代器，至于反向迭代器暂时先不考虑。

```cpp
	template<class T>
	class list {
		typedef __list_node_base<T> node;
		node* __init_head_node()
		{
			node* head = new node();
			head->_prev = head;
			head->_next = head;
			head->_val = T();
			return head;
		}
	public:
		typedef __list_iterator_base<T> iterator;

		list()
			:_head(__init_head_node())
			, _size(0)
		{}

		void push_back(const T& val)
		{
			node* oldTail = _head->_prev;
			node* newNode = new node(val);
			newNode->_next = _head;
			newNode->_prev = oldTail;
			oldTail->_next = newNode;
			_head->_prev = newNode;
			_size++;
		}
        
	private:
		node* _head;
		size_t _size;
	};
}
```

因为每次构造`list`都需要生成一个哨兵节点或头节点，所以我们单独实现了这个头节点的生成函数。然后，通过初始化列表来初始化成员变量`_head`。至于成员变量`_size`，在`list`的实现中并没有太大作用，主要是在实现成员函数`size`时，可以以常数时间获取链表的大小。

我们的迭代器只有一个成员变量，即指向节点的指针，这个指针是访问节点内部数据的通道。迭代器的功能是为容器中的数据提供一个标准的访问方式，因此数据的存在是迭代器有意义的前提。为了这个原因，我们的迭代器没有无参构造函数；但考虑到迭代器在使用时一定会有传参过程，所以拷贝构造函数是必不可少的。

`list`的迭代器是双向迭代器，因此我们只需要重载`++`和`--`操作。这两者又分为前置和后置，由于后置需要进行拷贝构造，所以建议在使用迭代器时优先选择前置版本。接下来，我们需要实现迭代器的相等与否的判断。

重点在于`*`和`->`这两种运算符的重载，因为它们体现了迭代器最重要的功能——访问数据。迭代器的设计目的是提供一套通用的方式来访问容器中的数据，通过一系列运算符重载，使其能像指针一样工作。

对于内置数据类型，我们可以直接用`*ptr`来获取值。而对于自定义类型，使用`(*ptr).member`会显得繁琐，所以我们有了`ptr->member`这种更简洁的方式。既然迭代器模仿指针，自然也需要重载`*`和`->`。

重载`*`很简单，只需返回模板类型的引用即可。至于`->`，需要特别说明的是，因为我们使用的是类模板，所以无法确定`T`是什么自定义类型，也无法知道它有哪些成员和成员的类型。因此，不能直接使用`T->member`的方式。

那么，当我们重载迭代器的`->`操作时，如何获取成员呢？C++对此做了特别处理：在重载`->`时，只需返回`T`的指针。然后编译器会根据这个指针找到对应的成员。例如，如果`T`是一个结构体 `{int a; int b};`，当有人写`iterator->a`时，编译器会将其理解为`T*->a`，而这个`T*`就是通过`->`重载获得的。

```cpp
template<class T>
struct __list_iterator_base {
	typedef __list_node_base<T> node;
	node* _ptr;
	__list_iterator_base(node* ptr)
		:_ptr(ptr)
	{}

	__list_iterator_base(const __list_iterator_base& obj)
		:_ptr(obj._ptr)
	{}
    
	// 迭代器的主要作用是访问数据，而不是管理数据（这是`list`的职责）。
	// 所以，我们不需要为迭代器写析构函数。
	// 另一个原因是，指针是内置类型，自然不需要析构。
    
	__list_iterator_base& operator++()
	{
		_ptr = _ptr->_next;
		return *this;
	}

	__list_iterator_base& operator++(int)
	{
		__list_iterator_base ret = *this;
		_ptr = _ptr->_next;
		return ret;
	}

	__list_iterator_base& operator--()
	{
		_ptr = _ptr->_prev;
		return *this;
	}

	__list_iterator_base& operator--(int)
	{
		__list_iterator_base ret = *this;
		_ptr = _ptr->_prev;
		return ret;
	}

	T& operator*() const
	{
		return _ptr->_val;
	}

	T* operator->()const
	{
		return &(_ptr->_val);
	}

	bool operator!=(const __list_iterator_base& obj)const
	{
		if (_ptr != obj._ptr)
			return true;
		else
			return false;
	}

	bool operator==(const __list_iterator_base& obj)const
	{
		if (*this != obj)
			return false;
		else
			return true;
	}
};
```

链表的具体实现很简单，因此我们就不细说了，实在觉得有困难，可以看我之前使用C语言实现《双向带头循环链表》的，里面也具有对应的学习笔记，详细说明了链表的实现逻辑。

```cpp
iterator begin()
{
	// 隐式类型转换
	return _head->_next;
}

iterator end()
{
	return _head;
}

bool empty()
{
	if (begin() == end())
		return true;
	else
		return false;
}

size_t size()
{
	return _size;
}

iterator insert(iterator pos, const T& val)
{
	// iterator全公开直接访问
	node* curr = pos._ptr;
	node* prev = curr->_prev;
	node* newNode = new node(val);
	newNode->_prev = prev;
	newNode->_next = curr;
	curr->_prev = newNode;
	prev->_next = newNode;
	_size++;
	return newNode;
}

iterator erase(iterator pos)
{
	assert(!empty());
	node* curr = pos._ptr;
	node* prev = curr->_prev;
	node* next = curr->_next;
	prev->_next = next;
	next->_prev = prev;
	delete curr;
	_size--;
	// 修正外部失效迭代器
	return next;
}

void pop_back()
{
	erase(--end());
}

void push_front(const T& val)
{
	insert(begin(), val);
}

void pop_front()
{
	erase(--end());
}

void clean()
{
	list::iterator it = begin();
	while (it != end())
	{
		// 连着删除，迭代器失效
		// 使用返回值修正迭代器
		it = erase(it);
	}
}

~list()
{
	clean();
	delete _head;
}

// 理论上应该用const list& l
// 但还没写const_iterator 
list(list& l)
	:_head(__init_head_node())
	, _size(0)
{
	// 常引用提升效率
	for (const auto& e : l)
	{
		push_back(e);
	}
}

// 与拷贝构造同理，暂时用list& l
list& operator=(list& l)
{
	if (this != &l)
	{
		clean();
		for (auto& e : l)
		{
			push_back(e);
		}
	}
	return *this;
}

void swap(const list& l)
{
	std::swap(_head, l._head);
	std::swap(_size, l._size);
}
```

接下来我们实现常迭代器。还记得我们一般迭代器的两个关键重载吗？`*` 和 `->`。这两个运算符是访问容器内部元素的手段，其中 `*` 返回元素的引用，因此可以被修改；而 `->` 返回元素的指针，同样可以被修改。

设计常迭代器的目的是保护容器内部的元素不被修改。在实现某些不修改元素的函数时，为了提高效率并保护元素，通常会传递容器的常引用，这时常迭代器就发挥了重要作用。

既然普通引用和普通指针指向的内容可以被修改，那么我们可以用常引用和常指针替代。这就是常迭代器的实现思路：让 `*` 返回常引用，`->` 返回常指针。至于基础迭代器模板的其他部分，它们与元素访问无关，主要是为了遍历元素，因此无需修改。

```cpp
template<class T>
struct __list_const_iterator_base {
	typedef __list_node_base<T> node;

	// 为了方便，这里再对它自己重命名一下
	typedef __list_const_iterator_base<T> self;

	node* _ptr;

	__list_const_iterator_base(node* ptr)
		:_ptr(ptr)
	{}

	__list_const_iterator_base(const self& obj)
		:_ptr(obj._ptr)
	{}

	self& operator++()
	{
		_ptr = _ptr->_next;
		return *this;
	}

	self& operator++(int)
	{
		self ret = *this;
		_ptr = _ptr->_next;
		return ret;
	}

	self& operator--()
	{
		_ptr = _ptr->_prev;
		return *this;
	}

	self& operator--(int)
	{
		self ret = *this;
		_ptr = _ptr->_prev;
		return ret;
	}

	const T& operator*() const
	{
		return _ptr->_val;
	}

	const T* operator->()const
	{
		return &(_ptr->_val);
	}

	bool operator!=(const self& obj)const
	{
		if (_ptr != obj._ptr)
			return true;
		else
			return false;
	}

	bool operator==(const self& obj)const
	{
		if (*this != obj)
			return true;
		else
			return false;
	}
};
```

```cpp
public:
	// 迭代器要被外部使用，因而放在公共域
	typedef __list_iterator_base<T> iterator;
	typedef __list_const_iterator_base<T> const_iterator;

const_iterator begin()const
{
	return _head->_next;
}


const_iterator end()const
{
	return _head;
}

list(const list& l)
	:_head(__init_head_node())
	, _size(0)
{
	for (const auto& e : l)
	{
		push_back(e);
	}
}

list& operator=(const list& l)
{
	if (this != &l)
	{
		clean();
		for (auto& e : l)
		{
			push_back(e);
		}
	}
	return *this;
}
```

不过这样有个问题，`__list_iterator_base`和`__list_const_iterator_base`绝大多数都是一样的，太冗余了。所以就有了第二种方案，再添加两个模版参数，一个是`reference`【引用】，一个是`pointer`【指针】，对于普通迭代器，实例化的参数是`T T& T*`，而对于常迭代器，参数是`T const T& const T*`。

```cpp
template<class T, class ref, class ptr>
struct __list_iterator_base {
	typedef __list_node_base<T> node;
	typedef __list_iterator_base<T, ref, ptr> self;

	node* _ptr;

	__list_iterator_base(node* ptr)
		:_ptr(ptr)
	{}

	__list_iterator_base(const self& obj)
		:_ptr(obj._ptr)
	{}

	self& operator++()
	{
		_ptr = _ptr->_next;
		return *this;
	}

	self& operator++(int)
	{
		self ret = *this;
		_ptr = _ptr->_next;
		return ret;
	}

	self& operator--()
	{
		_ptr = _ptr->_prev;
		return *this;
	}

	self& operator--(int)
	{
		self ret = *this;
		_ptr = _ptr->_prev;
		return ret;
	}

	ref operator*() const
	{
		return _ptr->_val;
	}

	ptr operator->()const
	{
		return &(_ptr->_val);
	}

	bool operator!=(const self& obj)const
	{
		if (_ptr != obj._ptr)
			return true;
		else
			return false;
	}

	bool operator==(const self& obj)const
	{
		if (*this != obj)
			return true;
		else
			return false;
	}
};
```

```cpp
public:
	// 迭代器要被外部使用，因而放在公共域
	typedef __list_iterator_base<T, T&, T*> iterator;
	typedef __list_iterator_base<T, const T&, const T*> const_iterator;
```

SGI的原码用的就是这种方案。

------------------

# 模版参数`typename`



完全可以换一个例子谈 class 和 typename 之间的区别, 其实主要的就是显式提醒编译器, typename 后面我确定是个类型名, 你不要把他当成什么静态成员变量之类的东西. 我觉得我之前的解释繁琐而且感觉也不是很对



下面我们写一下`print_list`，其实这个函数没什么实际价值，写这个主要是为了引出模版参数中`typename class`的区别

```cpp
void print_list(const wind::list<int> l)
{
	wind::list<int>::const_iterator it = l.begin();
	while (it != l.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}
```

这个函数有一个缺陷：只适用于`wind::list<int>`，所以，下面我们要把它写成模版函数。

```cpp
template<class T>
void print_list(const wind::list<T> l)
{
	wind::list<T>::const_iterator it = l.begin();
	while (it != l.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}
```

然后我们发现就编译不通过了，同时编译器输出了一条错误信息：`error C7510: “const_iterator”: 类型 从属名称的使用必须以“typename”为前缀`

这是因为语法检查的时候出现了问题：由于`T`不确定，所以语法检查的时候编译器无法实例化出一个具体的`list`模版，因此它无法确定`const_iterator`到底是个什么东西，尽管它大致猜出来是个类型，但它不敢确定，所以它提示`error C7510: “const_iterator”: 类型 从属名称的使用必须以“typename”为前缀`，这条信息的意思就是，你加个`typename`前缀的时候，编译器就不会提前对该模版函数进行语法检查，它会直接跳过，等到你真正调用`print_list`的时候，有了确定的`T`后，编译器才回过头来依据这个具体的`T`对该模版函数进行检查，并且检查完后再实例化一下，此时`T`就是确定的了，`wind::list<T>`就是一个确定的类型，编译器就可以真正地进入类域确定`const_iterator`到底是个什么东西。

```cpp
template<typename T>
void print_list(const wind::list<T> l)
{
	typename wind::list<T>::const_iterator it = l.begin();
	while (it != l.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}
```

还可以进一步优化：

```cpp
template<typename container>
void print_containers(const container obj)
{
	typename container::const_iterator it = obj.begin();
	while (it != obj.end())
	{
		std::cout << *it << " ";
		++it;
	}
	std::cout << std::endl;
}

void test5()
{
	std::list<int> l;
	std::vector<std::string> v;
	l.push_back(1);
	l.push_back(2);
	l.push_back(3);
	l.push_back(4);
	l.push_back(5);

	v.push_back("abc");
	v.push_back("def");
	v.push_back("ghi");
	v.push_back("jkl");
	v.push_back("mno");

	print_containers(l);
	print_containers(v);
}
```

![image-20241101120727147](https://img.mdwind.online/md/202411011207255.png)

以后我们会学仿函数，就可以让本不支持io重载的`*it`变得可以被流插入，流提取，这样就真的什么都可以用了。

# 后日谈

我们写`vector`的时候有一个名叫“深层次的浅拷贝”问题，这在`list`中是不存在的，`vector`有这个问题是因为它扩容时需要挪动数据，此时使用`memcpy`只拷贝对象就会发生这个问题，`list`扩容时不会挪动数据，所以没有这方面的困扰。

# end