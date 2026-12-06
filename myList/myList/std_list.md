# 双向链表与 `std::list` 模拟实现（myList）

## 链表的前置知识（Prerequisites）

### 从连续存放到用指针维持顺序（From Contiguous Storage to Linked Nodes）

在 `vector` 里，逻辑上相邻的元素在内存里也相邻。知道起始地址和下标，就能直接找到元素。如果要在中间插入一个元素，即使还有容量，通常也得把插入位置及其后的元素整体往后挪。

能不能让后面的元素留在原处？可以让每个元素所在的节点记住下一个节点的地址。原来是 `A` 接着 `B`，现在只需让 `A` 接到新节点，再让新节点接到 `B`。节点的地址可以分散，元素的顺序由链接维持，这就是**链式存储（Linked Storage）**。

![顺序存储按下标定位，链式存储沿 next 指针访问同一序列](https://img.mdwind.online/img/20261128121330618.png)

这也改变了定位的方式。要找链表的第 3 个元素，得从首节点沿指针走两步。**找到位置和修改链接的开销要分开计算**：手里已经拿到目标节点时，插入或摘下一个节点通常只改固定数量的链接；但从头寻找任意位置，最坏要遍历整条链。节点分配、元素的构造与销毁，以及分散访问带来的缓存局部性下降，也都会影响实际耗时。

### 先用一个指针把节点串起来（Singly Linked List）

先只存整数。每个节点的 `value` 是**数据域**，用来存元素；`next` 是**指针域**，用来存后继节点的地址。链外还需要一个入口，也就是**头指针** `head`。在这个版本里，`head` 指向首个数据节点，尾节点的 `next` 是 `nullptr`。空表没有数据节点，`head` 也是 `nullptr`。

```cpp
#include <iostream>

struct Node {
    int value;
    Node* next;
};

void print(const Node* head) {
    for (const Node* curr = head; curr != nullptr; curr = curr->next) {
        std::cout << curr->value << ' ';
    }
}
```

假设已经拿到 `A`，要把新节点 `X` 插在它和 `B` 之间。先用 `X->next = A->next` 接住原有后继，再用 `A->next = X` 把 `X` 接进来——如果先改 `A` 的链接，原来的后继地址就丢了。反过来，要摘下 `A` 后面的 `X`，先用 `A->next = X->next` 让 `A` 绕过 `X`，再销毁摘下的节点。`A` 如果是尾节点，插入时接住的就是 `nullptr`，同样的写法仍然成立。

![单向链表先让 X 指向原后继 B，再让 A 指向 X，摘链后 A 重新指向 B](https://img.mdwind.online/img/20261128121332352.png)

不过刚才有两个前提：我们手里有前驱 `A`，而且 `A` 是个有效节点。如果手里只有待删除节点 `X`，要怎样找到 `A`？如果 `X` 已经是首节点，又有谁能替它保存链表的新入口？

### 给节点加上前驱指针（Doubly Linked List）

从 `X` 出发，`next` 能带我们找到 `B`。要修改 `A` 的链接，手里只有 `X` 的地址时，通常得从头找它的前驱；在 `X` 前面插入也会遇到同样的问题。

给节点再添一个 `prev`，就能用 `X->prev` 直接拿到前驱，也可以沿 `prev` 反向遍历。这样得到的是**双向链表**。代价是每个节点多存一个指针，插入或删除时也要维护两个方向的链接。

![单向节点只有 next，双向节点有 prev 和 next，非循环链表的两端用 nullptr 表示边界](https://img.mdwind.online/img/20261128121332988.png)

现在回到第二个问题：首节点的 `prev` 依然是 `nullptr`，改动首节点时还要单独更新头指针。

### 在首节点之前留一个固定位置（Sentinel Node）

可以在首个数据节点之前加一个**头节点**，也叫**哨兵节点（Sentinel Node）**。头指针 `head` 保存的是哨兵的地址，哨兵的 `next` 才保存首个数据节点的地址。哨兵参与链接，但不存有效数据，遍历时从它后面开始。空表仍有哨兵，在线性结构里，此时哨兵的 `next` 是 `nullptr`。

![不带头时 head 指向首个数据节点，带头时 head 指向哨兵 HEAD](https://img.mdwind.online/img/20261128121333667.png)

现在要在最前面插入一个节点，就按普通的后插步骤，把新节点接到哨兵后面；删除首个数据节点时，也能由哨兵绕过这个节点。整个过程中，`head` 始终指向同一个哨兵。图里用的是单向链表，因为固定入口和前驱指针是两个可以独立做出的选择。

### 让尾节点接回开头（Circular Linked List）

非循环链表走到尾部，再沿 `next` 走一步会得到 `nullptr`。把尾节点的 `next` 接回开头，就形成了**循环链表**——不带头时接回首个数据节点，带头时可以接回哨兵。

![非循环链表的尾节点指向 nullptr，循环链表的尾节点指回首节点](https://img.mdwind.online/img/20261128121334337.png)

遍历也要换个结束条件。带哨兵时，从 `head->next` 起步，再次遇到哨兵便停止；空表会在进入遍历时直接遇到哨兵。

### 用双向带头循环链表实现容器（Doubly Circular Sentinel List）

前面三个选择分别回答三个问题：节点能直接找到哪些邻居？链表有没有一个固定的哨兵？边界处的链接接到哪里？把前驱指针、哨兵和循环链接放在一起，就得到接下来要用的**双向带头循环链表**。

![双向带头循环链表在空表时双向自连，非空时哨兵连接首尾数据节点](https://img.mdwind.online/img/20261128121334953.png)

空表里，哨兵的 `next` 和 `prev` 都指回自己。非空时，沿哨兵的 `next` 能直接找到首节点，沿 `prev` 能直接找到尾节点；首节点的 `prev` 与尾节点的 `next` 都接回哨兵。只有一个元素时，首尾是同一个数据节点，它的两个链接都指向哨兵。

有了这种结构，在 `pos` 前插入只需把新节点接到 `pos->prev` 和 `pos` 之间。取哨兵为 `pos` 就是尾插，即使当前是空表，同样的重接步骤也能把第一个节点接进来。

![双向链表插入 X 后维护两侧链接，删除 X 后重新接上 A 和 B](https://img.mdwind.online/img/20261128121335560.png)

删除时，把数据节点的前驱和后继接回彼此，再销毁该节点。如果删掉的是唯一一个数据节点，两个邻居都是哨兵，重接后就自然恢复为双向自连。这也解释了后面会用到的两个位置：在我们实现的容器中，`begin()` 对应哨兵的 `next`，`end()` 对应哨兵这个尾后边界。空表时两者相等，`end()` 不能解引用。

接下来先看看 `std::list` 对外提供怎样的接口。C++ 标准要求它支持双向迭代，并规定给定有效位置时插入或删除单个元素的复杂度为 $O(1)$。内部结构由实现者决定，这里选择双向带头循环链表，就是因为首尾能直接取得，表中和首尾也能共用同一套指针重接规则。

## `std::list` 概览与使用（Overview and Usage）

### 文档概览（Documentation Overview）

翻一下 [cplusplus.com 的 `std::list` 文档](https://legacy.cplusplus.com/reference/list/list/)，可以把 `std::list` 的核心特点归结为几句话：

- 它是一个**序列容器**，底层实现为双向链表，元素按严格线性顺序排列，但存储在彼此独立的内存位置上。
- 与 `vector`、`deque` 相比，在已经拿到迭代器的前提下，它在任意位置插入、删除或转移元素都是 $O(1)$ 的；缺点是不支持随机访问，想找第 $k$ 个元素必须从已知位置一步步走过去（$O(n)$），而且每个节点都要多存两个指针，存大量小对象时额外内存开销比较明显。
- 标准库里还有个 `std::forward_list`，它是单向链表，只能向前遍历，换取更小的节点体积。

除了和 `vector` 类似的构造、迭代器、容量（`empty`/`size`/`max_size`）、首尾访问（`front`/`back`）和增删接口之外，`std::list` 还有一组针对链表结构专门提供的成员操作：

- `splice`：在链表之间（或同一链表内部）直接转移节点；
- `remove` / `remove_if`：按值或按条件删除元素；
- `unique`：去除相邻的重复元素；
- `merge`：归并两条有序链表；
- `sort`：链表专属排序；
- `reverse`：反转链表顺序。

### 常见接口使用与性能对比（Usage and Performance）

#### 1. 专属排序 `sort` 与迭代器分类

与 `vector` 不同，`list` 有自己专属的 `sort` 成员函数，不能直接丢给算法库里的 `std::sort`。这和底层结构直接相关：`std::sort` 需要的是**随机访问迭代器**（支持 `+`、`-` 等跨步运算），而 `list` 的节点地址不连续，提供的是**双向迭代器**（只支持 `++` 和 `--`）。

先看看基本用法，这里我用自己之前写的 `wind::allocator` 包装了一下 `std::list`（大家平时直接写 `std::list<int>` 就行）：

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
```

默认是升序。如果想降序排列，可以传入 `std::greater<int>()`。注意一下，在之前排序专题里我们说过，标准库默认比较器是 `std::less`，我们自己排序专题里默认用的是 `wind::greater`，虽然叫法相反，但只是看待顺序的视角不同，默认排出来的都是升序。

```cpp
    auto cmp = std::greater<int>();
    lt.sort(cmp);
```

```bash
[wind@ubuntu-asus build]$ ./main-debug
5 4 3 2 1 
```

#### 2. `list::sort` 与 `vector` + `std::sort` 性能实测

实际上，日常写代码很少直接用 `list::sort`，因为它的效率确实偏低。常见的做法反而是：先把 `list` 里的数据拷贝或移动到 `vector`，用 `std::sort` 排完，再写回 `list`。

为了看看差距到底有多大，我在 Release 模式下做了两组测试。测试思路很简单：用固定种子的随机数生成器造出 $10\,000$、$100\,000$、$1\,000\,000$ 个 `int`，保证同一轮各组输入完全一致；用 `std::chrono::steady_clock` 只给排序阶段计时，先跑几轮预热，再轮换顺序跑 15~16 轮取中位数，并在计时结束后校验排序结果。

第一组先直接对比 `vector` + `std::sort` 和 `list::sort`：

| 元素数 | `vector` + `std::sort` | `list::sort` | `list` 耗时 / `vector` 耗时 |
| ------ | ---------------------- | ------------ | --------------------------- |
| 10,000 | 0.310 ms | 0.879 ms | 2.84 倍 |
| 100,000 | 3.503 ms | 14.883 ms | 4.25 倍 |
| 1,000,000 | 39.710 ms | 330.176 ms | 8.31 倍 |

第二组把“经 `vector` 拷贝/移动往返”也加进来一起测：

| 元素数 | `list::sort` | 经 `vector` 拷贝往返 | 经 `vector` 移动往返 |
| ------ | ------------ | -------------------- | -------------------- |
| 10,000 | 0.881 ms | 0.371 ms | 0.365 ms |
| 100,000 | 14.293 ms | 4.626 ms | 4.508 ms |
| 1,000,000 | 336.207 ms | 54.686 ms | 51.028 ms |

```bash
[wind@ubuntu-asus build]$ ./main-release
每次排序耗时的中位数（ms）
         N     vector + sort        list::sort  via vector(copy)  via vector(move)
     10000             0.300             0.881             0.371             0.365
    100000             3.463            14.293             4.626             4.508
   1000000            39.478           336.207            54.686            51.028
```

数据很直观：一百万个元素时，哪怕算上往返搬运的时间，借道 `vector` 排序依然比直接调 `list::sort` 快 6 倍以上。原因我们在排序专题里聊过——`vector` 连续存放对 CPU 缓存非常友好，而链表节点东一个西一个，访问时缓存命中率低得多。至于这里拷贝和移动差距不大，是因为测的是 `int`，本身不管理堆内存，拷贝和移动本质一样。

#### 3. 归并（`merge`）

`merge` 可以把两条已经有序的链表合并成一条：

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

```

![image-20261130155711691](https://img.mdwind.online/img/20261130155711969.png)

不管是左值版本还是右值版本，归并完之后，源链表 `x` 上的节点都会直接转移到目标链表里，`x` 变空；右值版本主要是为了方便直接传临时匿名对象。

#### 4. 去重（`unique`）

`unique` 用来去掉相邻的重复元素，所以通常得先保证链表有序：

```cpp
#include <iostream>
#include <list>

#include "allocator.hpp"

template <typename T>
using list = std::list<T, wind::allocator<T>>;

int main() {
    list<int> l{1, 1, 2, 2, 4, 4};
    l.unique();

    for (const auto& e : l) {
        std::cout << e << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

```bash
[wind@ubuntu-asus build]$ ./main-debug
1 2 4 
```

#### 5. 移除特定元素（`remove` 与 `remove_if`）

`remove` 会移除链表中所有等于指定值的元素：

![image-20261130165455034](https://img.mdwind.online/img/20261130165455229.png)

```bash
[wind@ubuntu-asus build]$ ./main-debug
2 2 4 4 
```

还有一个 `remove_if`，它是传入一个可调用对象（可以是函数指针、之前说过的仿函数，或者已经用过但后面才细讲的 lambda 表达式），满足条件的就删掉：

![image-20261130170022405](https://img.mdwind.online/img/20261130170022585.png)

```bash
[wind@ubuntu-asus build]$ ./main-debug
1 1 
```

#### 6. 转移（`splice`）

`splice` 可以在链表之间直接转移节点，支持转移单个元素、一段区间或者整条链表：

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
    std::cout << "list1# " << l1;
    std::cout << "list2# " << l2;

    l1.splice(++l1.begin(), l2, ++l2.begin(), --l2.end());
    std::cout << "list1# " << l1;
    std::cout << "list2# " << l2;

    l1.splice(++l1.begin(), l2);
    std::cout << "list1# " << l1;
    std::cout << "list2# " << l2;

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
```

## 模拟实现（Implementation）

### 节点与哨兵的三种设计思路（Node and Sentinel Design）

在正式写代码之前，先看看下面这张图，它代表了实现链表的三种思路：

![image-20261130215306155](https://img.mdwind.online/img/20261130215306388.png)

前面我们已经知道，双向带头循环链表需要一个哨兵，空表时哨兵的 `prev` 和 `next` 都指向自己。现在要把这个结构写成 C++，还有一个问题：**这两个指针究竟指向什么？**

最直接的做法，是把元素 `T`、前驱指针和后继指针都放在同一个 `node` 里，哨兵也用 `node`。这样沿着链表走到哪里，手里拿到的都是 `node*`，取元素直接访问成员就行。但问题也出在这里：既然哨兵和数据节点是同一个类型，构造哨兵时就得一起构造它里面的 `T`。假如 `T` 是一个必须传入任务编号才能构造的 `Job`（没有默认构造函数），按这种写法，光是创建一个空的 `list<Job>` 就会编译报错。

再想一下，哨兵究竟需要哪些成员？它只需要接到首尾、充当遍历终点，这两件事只用得上 `prev` 和 `next`。因此，可以把这两个指针单独提出来组成一个 `link`。**哨兵直接用 `link`，数据节点则把 `link` 作为自己的成员**，再另外保存一个 `T`。现在两边仍然能连成一圈，只是箭头的落点变了——从哨兵走到第一个数据节点，拿到的是那个节点里 `links` 成员的地址。

这又带来一个新问题：沿着 `next` 拿到 `link*` 以后，怎样读到外层节点里的 `T`？

顺着这个思路，可以先想到一种过渡写法：在每个数据节点的 `link` 里多存一个 `owner` 指针，指回它所在的 `node`；哨兵独立存在，它的 `owner` 是 `nullptr`：

```cpp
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
```

顺便提一句，把这个思路再往前推一步，就能接上 Linux 内核里的经典设计（[Linux 内核链表文档](https://docs.kernel.org/core-api/list.html) · [进程遍历源码](https://github.com/torvalds/linux/blob/master/include/linux/sched/signal.h)）：一个对象（比如进程描述符 `task_struct`）可以嵌入**多组链接**，同时挂在多条链表上；因为内核明确知道外层类型和成员名，就能用 `container_of` 按成员偏移直接算回外层对象地址，连 `owner` 指针都省了。但在我们的泛型 `list<T>` 里，`T` 由使用者任意传入，C++ 标准并不保证对任意 `T` 都能把第一个成员的地址直接强转回外层对象地址。

回到上面那段带 `owner` 的代码——它确实能用，但写到这里，我自己觉得有点别扭。`node<T>` 写成模板很自然，因为它要存一个 `T`；可 `prev` 和 `next` 只是接线，本来跟 `T` 没什么关系。现在为了让 `owner` 指回外层节点，我们又被迫把 `link` 也写成了模板，绕了一圈，只负责接线的东西也得知道元素是什么类型。

本来**继承以及后续的多态**是挺复杂的东西，我原打算放到后面的章节再系统讲。但这里权衡了一下利弊，我觉得可以先借用继承里最基础的一小部分，把节点结构写干净——继承那些更复杂、更核心的机制，我们留到后面再细说。

这里我们用到的其实只有一件事：**让数据节点 `node<T>` 继承链接类型 `link`**。

```cpp
class link {
   public:
    link*& prev() noexcept { return _prev; }
    link*& next() noexcept { return _next; }

    const link* prev() const noexcept { return _prev; }
    const link* next() const noexcept { return _next; }

   private:
    link* _prev = nullptr;
    link* _next = nullptr;
};

template <class T>
struct node : public link {
    T _value;

    node() = default;
    explicit node(const T& value) : _value(value) {}
    explicit node(T&& value) : _value(std::move(value)) {}
    template <class... Args>
    explicit node(Args&&... args) : _value(std::forward<Args>(args)...) {}
};
```

你可以这样理解：每个 `node<T>` 对象内部都完整包含着一个 `link`（基类子对象）。在 C++ 里，**子类的指针（或引用）可以直接隐式转成基类的指针（或引用）**，这是继承机制本身保证的。所以接链时，直接把 `node<T>*` 交给 `link*`，它就自然指向其中的链接部分。

反过来，当迭代器要读取元素时，只要我们**确定**当前 `link*` 指向的确实是一个有效数据节点（而不是哨兵），就可以用 `static_cast<node<T>*>(current)` 把它安全地转回完整的 `node<T>*` 再去读 `_value`（参考 [C++ 工作草案 `static_cast`](https://eel.is/c++draft/expr.static.cast)）。哨兵本身就是一个独立的 `link`，外面没有套着 `node<T>`，走到它时只作遍历终点、绝不向下转换。

这样一来，**遍历始终只用 `link*`，取值才回到 `node<T>`**，`link` 保持为普通非模板类型，`owner` 也彻底省掉了。另外，我在节点的构造函数前加上了 `explicit`，是为了禁止编译器把一个元素值自动隐式转成节点；哪里只是传值、哪里在创建节点，从调用处一眼就能看出来。

### 元素类型约束与类框架（Element Constraints and Class Skeleton）

在搭 `wind::list` 框架之前，先说明一个阅读前提：下面我的代码里嵌入了空间配置器（`allocator`）和它的适配器（`allocator_traits`），这主要是我自己想借机把这套东西亲手写一遍试试水，**并不是当作初学者的必学内容**。配置器本身牵扯很广、写起来也比较繁琐，大家自己动手练习实现 `list` 时，完全按常规的 `new` 和 `delete` 来管理节点就行，遇到配置器相关的代码大可以略过，把注意力放在链表和迭代器的核心逻辑上。

先看 `list` 对模板参数 `T` 的约束。我们的实现要求 `std::is_object_v<T> && !std::is_array_v<T>`——也就是说 `T` 必须是对象类型（排除 `void`、引用、函数类型），且不能是 C 风格的原生数组（如 `int[5]`，因为原生数组不支持直接拷贝和赋值）。

如果你去翻标准库，会发现标准库还额外禁止了 `T` 带 `const` 和 `volatile`（合称 CV 修饰符）。**这里要明确一下：这并不是链表本体的问题——对于链表来说，节点里存一个 `const int` 或 `volatile int` 完全没问题；之所以禁止 CV，纯粹是标准库空间配置器那边的历史原因**：

- **为什么标准库配置器不支持 `const`**：早期 `std::allocator<T>` 有两个叫 `address` 的重载函数用来取地址，参数分别是 `T&` 和 `const T&`。如果 `T` 本身就带 `const`（比如 `const int`），多余的 `const` 会被合并消去，两个重载的参数就都变成了 `const int&`，构不成重载直接报错。标准委员会当年没选择为 `const` 单独写特化，而是直接把 `const` 排除在配置器之外；虽然后来 `address` 接口被废弃了，但这个约束作为习惯保留了下来。
- **什么是 `volatile`**：平时我们在代码里连续读两次同一个变量，如果编译器觉得中间没改过它，可能直接沿用第一次读到的结果（甚至缓存在寄存器里）。但看下面这段代码：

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

如果不加 `volatile`，编译器局部看下来觉得循环里没人改 `interrupt_flag`，就可能直接把循环优化成死循环。以后讲 Linux 中断或硬件状态寄存器时就会遇到这种场景——`volatile` 就是告诉编译器：**我这里写的每一次读或写本身都有意义，老老实实执行，别帮我优化掉。**

明确这些之后，我们先搭起 `wind::list` 的类型别名和私有成员（和 `vector` 很像）：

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
    using rvalue_reference = value_type&&;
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

这里有两点和 `vector` 不一样：

1. **配置器重绑定（`rebind`）**：对外暴露的是 `T` 的配置器，但链表真正在堆上分配和释放的是 `node<T>`。通过 `rebind_alloc<node_type>` 可以把 `T` 的配置器转换成兼容的节点配置器。（用 `new`/`delete` 的同学直接忽略这一块即可。）
2. **私有成员**：一共三个——哨兵位 `_head`、有效元素个数 `_size`、节点配置器 `_alloc`。理论上元素个数可以靠遍历数出来，但 C++ 标准要求 `size()` 必须是 $O(1)$，所以我们专门拿一个 `_size` 记着。

### 接口的实现顺序（Implementation Roadmap）

这次写 `list`，我们先让空表和首尾操作跑通，再写迭代器，接着把增删扩展到任意位置，最后再补全构造、赋值和链表专属算法。这样每完成一小步就能立刻测试验证：

| 顺序 | 公开接口 | 实现思路 |
| ---- | -------- | -------- |
| 1 | `list()`、`list(const Alloc&)`、`empty()`、`size()`、`max_size()`、`get_allocator()` | 先建立空表，能通过公开接口观察链表的状态。 |
| 2 | `~list()`、`clear()`、`emplace_back(args...)`、`pop_back()` | 走通最短闭环：创建空表 → 尾插 → 尾删 → 回到空表。 |
| 3 | `front()`、`back()`、`push_back`、`emplace_front`、`push_front`、`pop_front()` | 补齐首尾访问与头部增删。 |
| 4 | `begin()`、`end()`、`cbegin()`、`cend()` | 实现支持普通与常量的双向迭代器。 |
| 5 | `emplace(pos, ...)`、`insert(pos, ...)`、`erase(pos)`、`erase(first, last)` | 有了迭代器后，把增删扩展到任意位置和区间。 |
| 6 | 各类构造、拷贝/移动赋值、`swap()` | 完善对象生命周期管理与整条链的转移。 |
| 7 | `remove()`、`remove_if()`、`unique()`、`reverse()` | 基于遍历和删除实现常用成员操作。 |
| 8 | `splice()`、`merge()`、`sort()` | 实现零拷贝节点转移、有序归并及链表归并排序。 |

> **给初学者的阅读提示**：下面代码里会用到 `emplace` 系列（涉及**完美转发**）以及移动构造/移动赋值（涉及**右值引用**）。这两块语法我们前面虽然零星用过，但还没有正式系统讲过，所以大家看的时候不用被 `Args&&...` 或 `&&` 吓到——**它们底层的链表指针操作和左值版本一模一样**。自己练习时，只需要把普通的左值版本（`const value_type&`）写通就完全够了。

### 基础构造与状态查询（Constructors and Capacity）

先写最基础的两个构造函数（无参构造委托给带配置器版本，把哨兵初始化为双向自连），再补上几个状态查询接口：

```cpp
    explicit list(const allocator_type& alloc) : _alloc(alloc) {
        _head.prev() = &_head;
        _head.next() = &_head;
    }

    list() : list(allocator_type{}) {}

    size_type size() const noexcept { return _size; }

    [[nodiscard]] bool empty() const noexcept { return size() == 0; }

    size_type max_size() const noexcept { return node_allocator_traits_type::max_size(_alloc); }

    allocator_type get_allocator() const noexcept { return allocator_type(_alloc); }
```

稍微解释几个小细节：

- `_alloc(alloc)` 是用 `T` 的配置器去构造 `node<T>` 的配置器，这靠的是配置器自带的**跨类型转换构造函数**（`template <class U> allocator(const allocator<U>&) noexcept`），方便有状态的内存池在两种类型间共享状态；`get_allocator()` 则是反过来转回去。
- `[[nodiscard]]` 是给编译器看的提示：如果调用者调了 `empty()` 却没接收返回值，编译器就会发出警告。`const` 则不能省，不然 `const list` 对象连 `size()` 和 `empty()` 都调不了。
- `max_size()` 返回理论上的最大元素数（受整数类型范围或自定义配置器上限限制），不过和 `vector` 一样，它并不代表你机器当前真的还有这么多可用内存。

### 节点的创建销毁与首尾增删（Node Lifecycle and Front/Back Operations）

先把“申请内存 + 构造节点”和“析构节点 + 归还内存”拆成两个私有辅助函数，它们不操心链接关系，只管节点本身的生死：

```cpp
   private:
    template <class... Args>
    node_type* create_node(Args&&... args) {
        auto* p = node_allocator_traits_type::allocate(_alloc, 1);

        try {
            node_allocator_traits_type::construct(_alloc, p, std::forward<Args>(args)...);
        } catch (...) {
            // 如果元素构造中途抛异常，把刚申请的内存还回去，避免泄漏
            node_allocator_traits_type::deallocate(_alloc, p, 1);
            throw;
        }

        return p;
    }

    void destroy_node(node_type* p) noexcept {
        // 调用方已经先摘链，这里只负责析构并归还内存
        node_allocator_traits_type::destroy(_alloc, p);
        node_allocator_traits_type::deallocate(_alloc, p, 1);
    }
```

如果觉得上面 `Args&&...` 看着费劲，完全可以写成下面这种不用完美转发的平替版本（分别对应无参构造和拷贝构造；用 `new`/`delete` 的话直接 `new node_type()`、`new node_type(value)`、`delete p` 会更清爽）：

```cpp
node_type* create_node() {
    auto* p = node_allocator_traits_type::allocate(_alloc, 1);
    try {
        node_allocator_traits_type::construct(_alloc, p);
    } catch (...) {
        node_allocator_traits_type::deallocate(_alloc, p, 1);
        throw;
    }
    return p;
}

node_type* create_node(const value_type& value) {
    auto* p = node_allocator_traits_type::allocate(_alloc, 1);
    try {
        node_allocator_traits_type::construct(_alloc, p, value);
    } catch (...) {
        node_allocator_traits_type::deallocate(_alloc, p, 1);
        throw;
    }
    return p;
}
```

接下来先走通尾插和尾删。尾插的思路非常自然：通过 `_head.prev()` 找到原来的尾节点 `old_tail`，把新节点 `new_tail` 夹在 `old_tail` 和 `_head` 之间，改好四个指针，再把 `_size` 加一。尾删则反过来：找到 `old_tail` 和它的前驱 `new_tail`，把 `new_tail` 和 `_head` 直接连上，`_size` 减一，最后销毁 `old_tail`。

![尾插操作：有元素时插入新尾节点与空表插入第一个节点](https://img.mdwind.online/img/20261203165256666.png)

![尾删操作：删除普通尾节点与删除唯一节点后恢复空表](https://img.mdwind.online/img/20261203165256667.png)

```cpp
   public:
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

这里就能体会到哨兵位的好处了：无论是空表插入第一个节点，还是删掉唯一一个节点恢复空表，上面这套指针重接代码都**不需要任何特殊判断**。另外注意 `pop_back` 里把 `_head.prev()` 转成 `node_type*` 用了 `static_cast`——因为前面已经判断了 `!empty()`，我们百分百确定它指向的是数据节点而不是哨兵，不需要多态运行期检查（`dynamic_cast`，后面学多态再说）。

有了 `pop_back`，`clear` 和析构函数就水到渠成了。注意不同容器的 `clear` 语义略有不同：`vector::clear` 是析构元素但保留底层容量，而 `list::clear` 是把所有节点都一个个摘下来释放掉。

```cpp
    void clear() noexcept {
        while (!empty()) {
            pop_back();
        }
    }

    ~list() { clear(); }
```

头部增删和首尾元素访问的思路和上面几乎一模一样，只是把 `_head.prev()` 换成了 `_head.next()`，这里直接给出实现（至于 `push_back(const_reference)` 和 `push_front(const_reference)`，直接复用对应的 `emplace` 即可）：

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

### 双向迭代器设计（Bidirectional Iterator）

接下来是 `list` 的重头戏——迭代器。链表节点在内存中不连续，不能像 `vector` 那样直接拿原生指针当迭代器，必须自己写一个类模板，通过运算符重载让它用起来像指针一样。

动手之前先理清两个设计问题：

1. **`operator*` 和 `operator->` 返回什么？**
   原生指针有两种访问方式：`*ptr` 直接拿值（所以 `operator*` 返回元素引用），以及针对结构体的间接访问 `ptr->member`。但模板里我们根本不知道 `T` 有没有公开成员、成员叫什么。C++ 对此做了特殊规定：**`operator->` 只需返回指向 `T` 的指针**；当你写 `it->a` 时，编译器会自动把它理解成 `(it.operator->())->a`，顺着返回的指针去取成员 `a`。

2. **为什么我们用三个模板参数 `<bool IsConst, class T, class VoidPtr>`？**
   普通迭代器和常迭代器的代码 99% 都一样，只是访问权限不同。标准库因为禁止 `T` 带 `const`，通常只用 `<T, Ref, Ptr>` 就能区分普通迭代器和常迭代器；但我们的 `list` 允许 `T` 本身带 `const`（比如 `list<const int>`）。如果只靠传入 `const int*`，外部就分不清这到底是“`T = const int` 的普通迭代器”，还是“`T = int` 的常迭代器”——而迭代器对外暴露的 `value_type` 必须忠实保留原始的 `T`。所以这里单独加了一个 `bool IsConst` 来控制读写权限。

![image-20261204134312639](https://img.mdwind.online/img/20261204134312819.png)

先看迭代器的类型定义和成员变量：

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

这里的 `std::conditional_t<条件, 类型A, 类型B>` 就是编译期的三目运算符：条件为真选类型 A，为假选类型 B。`iterator_category` 是一个标签类型，用来向标准库算法表明“我是双向迭代器”；`link_pointer` 在常迭代器下是 `const wind::link*`（指向内容只读，但指针本身可以移动）。

接着补上构造函数。除了默认构造和用 `link_pointer` 构造外，我们还需要支持**普通迭代器隐式转换成常迭代器**——权限可以缩小，但绝不能放大（通过 `requires(IsConst && !OtherIsConst)` 把反向转换彻底堵死）：

```cpp
    list_iterator() noexcept = default;
    explicit list_iterator(link_pointer current) noexcept : _current(current) {}

    link_pointer base() const noexcept { return _current; }

    template <bool OtherIsConst>
        requires(IsConst && !OtherIsConst)
    list_iterator(const list_iterator<OtherIsConst, T, VoidPtr>& other) noexcept
        : _current(other.base()) {}
```

然后是解引用、自增自减和相等比较。这里给初学者提个醒：前置 `++it` 直接改自身并返回引用，后置 `it++` 必须先拷贝一份旧值再推进、最后按值返回旧值，所以平时遍历尽量写 `++it`。另外注意 `operator*()` 后面的 `const` 修饰的是迭代器本身（表示“解引用不会修改 `_current` 指针”），至于能不能修改节点里的 `_value`，是由 `IsConst` 决定的 `reference` 类型说了算的。

```cpp
    reference operator*() const noexcept {
        // 前提：当前位置指向有效数据节点而非哨兵
        return static_cast<node_pointer>(_current)->_value;
    }

    pointer operator->() const {
        return std::pointer_traits<pointer>::pointer_to(operator*());
    }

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

    // 支持普通迭代器与常迭代器直接比较
    template <bool OtherIsConst>
    bool operator==(const list_iterator<OtherIsConst, T, VoidPtr>& other) const noexcept {
        return _current == other.base();
    }
```

把迭代器引入 `wind::list` 内部，再暴露 `begin` / `end` / `cbegin` / `cend` 就可以了：

![image-20261205125627200](https://img.mdwind.online/img/20261205125627400.png)

```cpp
    iterator begin() noexcept { return iterator(_head.next()); }
    const_iterator begin() const noexcept { return const_iterator(_head.next()); }
    const_iterator cbegin() const noexcept { return begin(); }

    iterator end() noexcept { return iterator(&_head); }
    const_iterator end() const noexcept { return const_iterator(&_head); }
    const_iterator cend() const noexcept { return end(); }
```

### 任意位置插入与删除（`emplace`, `insert`, `erase`）

有了迭代器，就可以在任意位置插入和删除了。思路和前面的头尾增删完全一样，只是目标位置不再固定为 `_head` 或 `_head.next()`，而是调用方传进来的 `position`。

注意一个语法小点：标准库规定 `insert`、`emplace`、`erase` 接收 `const_iterator`（这样普通迭代器和常迭代器都能传进来），但我们从 `const_iterator` 里取出的底层指针是 `const link_type*`，没法直接改它的 `prev` 和 `next`，所以这里需要用 `const_cast` 去掉 `const`——因为这些成员函数本身是非 `const` 的，容器本身可修改，这里的去 `const` 是安全的。

![image-20261205121637307](https://img.mdwind.online/img/20261205121637521.png)

```cpp
    template <class... Args>
    iterator emplace(const_iterator position, Args&&... args) {
        auto* new_node = create_node(std::forward<Args>(args)...);

        auto* pos = const_cast<link_type*>(position.base());
        link_type* prev = pos->prev();

        new_node->prev() = prev;
        new_node->next() = pos;

        prev->next() = new_node;
        pos->prev() = new_node;
        ++_size;

        return iterator(new_node);
    }
```

删除也是同样的道理。特别提醒初学者：**`erase(position)` 执行后，原 `position` 指向的节点已经被释放了，原迭代器立即失效**，所以 `erase` 会返回被删节点的下一个位置，方便外部接住返回值继续遍历。

![image-20261205130655251](https://img.mdwind.online/img/20261205130655418.png)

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

单点版本写好后，单元素 `insert`、多元素 `insert`、区间 `insert`、初始化列表 `insert` 以及区间 `erase` 都可以直接复用它们。

对于多元素和区间插入，注意两点：一是要返回**第一个新插入节点**的迭代器（如果插入 0 个就原样返回 `position`）；二是每次都插在固定的 `position` 前面，这样插完正好保持原区间顺序，不会颠倒。区间 `insert` 的模板约束用了 `std::input_iterator` + `std::sentinel_for` + `std::is_constructible_v`，既兼容只能单遍读取的流迭代器，又保证了区间里的元素能用来构造 `value_type`。

```cpp
    iterator insert(const_iterator position, const_reference val) {
        return emplace(position, val);
    }

    iterator insert(const_iterator position, rvalue_reference val) {
        return emplace(position, std::forward<rvalue_reference>(val));
    }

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

    iterator insert(const_iterator position, std::initializer_list<value_type> il) {
        return insert(position, il.begin(), il.end());
    }

    iterator erase(const_iterator first, const_iterator last) {
        while (first != last) {
            first = erase(first);
        }
        return iterator(const_cast<link_type*>(last.base()));
    }
```

下面演示如何把区间 `[first, last)` 插到 `position` 前，并返回指向第一个新节点的迭代器：

https://github.com/user-attachments/assets/7c332039-0d2c-43dd-9aa2-5b7ff91e5a76

<video controls preload="metadata" width="760" src="https://img.mdwind.online/img/20261205133148287.mp4"></video>

<p><a href="https://img.mdwind.online/img/20261205133148287.mp4">打开区间插入演示视频（MP4）</a></p>

### 其余构造、赋值与交换（Constructors, Assignment, and Swap）

有了 `emplace_back` 和 `insert`，剩下的构造函数基本都是直接复用。先看左值相关的这几个（填充构造、区间构造、初始化列表构造、拷贝构造）：

```cpp
    explicit list(size_type n, const allocator_type& alloc = allocator_type{}) : list(alloc) {
        for (size_type i = 0; i < n; ++i) {
            emplace_back();
        }
    }

    list(size_type n, const_reference val, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), n, val);
    }

    template <std::input_iterator InputIterator>
        requires std::sentinel_for<InputIterator, InputIterator> &&
                 std::is_constructible_v<value_type, std::iter_reference_t<InputIterator>>
    list(InputIterator first, InputIterator last, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), first, last);
    }

    list(std::initializer_list<value_type> il, const allocator_type& alloc = allocator_type{})
        : list(alloc) {
        insert(cbegin(), il);
    }

    list(const self_type& other)
        : list(allocator_traits_type::select_on_container_copy_construction(
              other.get_allocator())) {
        insert(cbegin(), other.cbegin(), other.cend());
    }

    list(const self_type& l, const allocator_type& alloc) : list(alloc) {
        insert(cbegin(), l.cbegin(), l.cend());
    }
```

接下来是移动构造和移动赋值（初学者如果还没学右值引用，可以先大致扫一眼思路）。这里我们采取的策略是**只转移哨兵之外的数据链，不动哨兵本身**：把原链表的首尾有效节点接到当前链表的 `_head` 上，同时让首尾节点的 `prev`/`next` 指回新的 `_head`，最后把原链表恢复成自连空表。如果显式传入的配置器和对方不相等，就没法直接接管对方分配的节点，只能退化为借助 `std::make_move_iterator` 逐个移动元素。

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

赋值运算符思路也类似：先防自赋值（`this == &other`），清空当前链表，再按拷贝或移动的方式把新数据接进来：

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

    self_type& operator=(std::initializer_list<value_type> il) {
        clear();
        insert(cbegin(), il);
        return *this;
    }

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

`swap` 也很有意思：我们交换两个链表的 `_head.next()`、`_head.prev()` 和 `_size`。但**交换完千万别忘了修复哨兵回指**——如果交换前某条链表是空的，它的 `_head.next()` 原本指向的是**旧哨兵的地址**，换过来之后就指歪了；非空时，首尾节点的 `prev`/`next` 也还指着旧哨兵。所以我们写了个小 lambda `repair_head` 统一矫正一遍：

```cpp
    void swap(self_type& other) noexcept(
        allocator_traits_type::propagate_on_container_swap::value ||
        allocator_traits_type::is_always_equal::value) {
        if (this == &other) {
            return;
        }

        if constexpr (allocator_traits_type::propagate_on_container_swap::value) {
            using std::swap;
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

### 链表专属算法（List Operations）

#### 1. `remove_if` 与 `remove`

`remove_if` 的思路就是遍历整条链表，对每个元素调用谓词 `pred`，返回真就删掉。这里唯一容易踩的坑是**迭代时机**：必须先用 `auto it = curr++;` 把 `curr` 推进到下一个节点，再去 `erase(it)`，否则节点删掉后 `curr` 失效，再 `++` 就出问题了。

至于 `remove`，直接复用 `remove_if` 即可。注意 lambda 里我故意按值捕获 `[value]` 而没写 `[&value]`——万一用户传进来的 `value` 恰好就是这条链表里某个节点的引用，半路把它删了，按引用捕获就会变成悬垂引用。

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

    size_type remove(const_reference value) {
        return remove_if([value](const_reference current) { return current == value; });
    }
```

顺便解释一下 `requires std::predicate<Predicate&, const_reference>`：`std::predicate` 要求第一个类型能用后面的参数调用并返回布尔值；这里特意给 `Predicate` 加上左值引用 `&`，是因为函数体里 `std::invoke(pred, *it)` 传入的 `pred` 是左值，这样约束检查更严谨（能准确匹配带左值引用限定符 `operator()(...) &` 的仿函数）。

#### 2. `unique` 与 `reverse`

`unique` 的思路很直观：准备两个一前一后的迭代器 `kept` 和 `curr`。如果两者等价，就把后面的 `curr` 删掉，并接住 `erase` 返回的新后继继续比；如果不等价，就把 `kept` 移到 `curr`，`curr` 再往后走一格。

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

`reverse` 更有意思：反转链表并没有改变节点之间的相邻关系，只是把“前”和“后”彻底颠倒了。所以我们只需绕链表走一圈（包括哨兵 `_head`），把每个 `link` 的 `prev` 和 `next` 互换即可（换之前先把原来的 `next` 存下来，免得走丢）：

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

#### 3. `splice`（节点拼接）

`splice` 的核心是把节点直接从来源链表摘下来，接到当前链表的 `position` 前面，全程不触发任何元素构造或析构。正因为节点换了“东家”，跨链表拼接时必须保证两边的空间配置器相等，否则以后释放内存会出大问题。

三个重载（转移整条链表、转移单个节点、转移区间 `[first, last)`）的指针操作本质上都是“先从源链摘下 → 再接入目标链 → 跨链表时更新双方 `_size`”。要注意的是，单节点和区间版本允许**内部拼接**（即 `this == &other`），所以要做一下无意义移动的早退判断（比如单节点本来就在 `position` 前面，或者区间末尾刚好就是 `position`），且同链表内部拼接不需要数节点个数、也不需要改 `_size`。

```cpp
    // 1. 转移整条链表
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

    void splice(const_iterator position, self_type&& other) { splice(position, other); }

    // 2. 转移单个节点（允许同链表内部移动）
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

        // 从来源链表摘下 x
        link_type* prev_x = x->prev();
        prev_x->next() = next_x;
        next_x->prev() = prev_x;

        // 把 x 接到 position 前面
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

    // 3. 转移区间 [first, last)（允许同链表内部移动，要求 position 不在区间内）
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

        // 摘下 [first, last)
        before_range->next() = after_range;
        after_range->prev() = before_range;

        // 整段接到 position 前面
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

#### 4. `merge`（归并两条有序链表）

前面写归并排序时（[前文：归并排序](https://blog.csdn.net/venti0411/article/details/171434115)），我们把两个有序区间归并到暂存区再写回去。现在有了 `splice`，就可以直接把右边链表的节点零拷贝地拼到左边该放的位置：

```cpp
    void merge(self_type& other) { merge(other, std::less<value_type>{}); }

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

代码里主要注意三处：

1. **比较时把右边放在前面**：默认用 `std::less`，所以 `std::invoke(comp, *right, *left)` 为真表示右边严格小于左边，这时才把右节点拼过来；两值相等时先让 `left` 往前走，保证稳定性。
2. **先移动迭代器，再移动节点**：`auto node = right++;` 让 `right` 先指向来源链表的下一个节点。要是等 `splice` 完再走，顺着 `node` 走的就是目标链表了。
3. **尾部收尾**：左边先走完时，直接 `splice(cend(), other)` 把右边剩下的整段接到尾部即可。

#### 5. `sort`（自底向上归并排序）

最后的排序还是采用自底向上的归并思路：从步长 `width = 1` 开始，每轮把相邻两段长度为 `width` 的有序子链归并成一段，然后 `width *= 2` 翻倍，直到覆盖整条链表。归并过程直接复用内部 `splice`，同样无需额外内存。

以 `[4, 2A, 3, 1, 2B]` 为例，观察链表怎样从单节点区间开始逐轮归并，以及为什么值相等时先取左段的节点能保持稳定性：

<video controls preload="metadata" width="720" src="https://img.mdwind.online/img/20261205230327897.mp4"></video>

[打开图床视频](https://img.mdwind.online/img/20261205230327897.mp4)

https://github.com/user-attachments/assets/5b73ea7a-9d8e-4765-a044-339508b8f7a4

```cpp
    void sort() { sort(std::less<value_type>{}); }

    template <class Compare>
        requires std::strict_weak_order<Compare&, const_reference, const_reference>
    void sort(Compare comp) {
        for (size_type width = 1; width < _size;) {
            auto run_begin = cbegin();
            size_type remaining = _size;

            // 剩余节点超过一段的长度，才有右段可归并
            while (remaining > width) {
                auto left = run_begin;
                auto right = run_begin;

                for (size_type i = 0; i < width; ++i) {
                    ++right;
                }

                size_type left_remaining = width;
                size_type right_remaining = std::min(width, remaining - width);
                remaining -= width + right_remaining;

                // 在改链之前，记住下一对有序段的起点
                auto next_run = right;
                for (size_type i = 0; i < right_remaining; ++i) {
                    ++next_run;
                }

                while (left_remaining != 0 && right_remaining != 0) {
                    if (std::invoke(comp, *right, *left)) {
                        // 先让 right 前进，再把原节点接到 left 前面
                        auto node = right++;
                        splice(left, *this, node);
                        --right_remaining;
                    } else {
                        // 两边等价时先走左段，保持稳定性
                        ++left;
                        --left_remaining;
                    }
                }

                run_begin = next_run;
            }

            // 本轮已覆盖整条链表，也避免 width 翻倍溢出
            if (width >= _size - width) {
                break;
            }
            width *= 2;
        }
    }
```

## 模板参数与 `typename`（Dependent Names）

最后顺便聊一个写模板时经常会撞到的语法点：`class` 和 `typename` 的区别。在 `template <class T>` 和 `template <typename T>` 里，这两个关键字完全等价；但在模板函数或模板类内部，当你通过模板参数去访问它里面的嵌套名称时，就必须显式加上 `typename`。

看下面这个最直观的对比：

```cpp
struct A {
    using value = int;       // 嵌套类型别名
};

struct B {
    static int value;        // 静态成员变量
};

template <class T>
void foo() {
    // T::value * x;  <-- 在 T 还没确定之前，编译器犯难了：
    // 如果 T 是 A，这是声明一个指向 A::value 的指针 x；
    // 如果 T 是 B，这是把静态成员 B::value 乘以变量 x。
    typename T::value x{};   // 显式提醒编译器：T::value 肯定是个类型名，别当成静态成员
}
```

在实例化之前，编译器并不知道 `T` 到底是 `A` 还是 `B`，所以 C++ 干脆规定：**默认把 `T::name` 这种依赖模板参数的名称当成非类型（比如静态成员变量）来处理**。当我们确定它是个类型名时——比如前面写 `using node_allocator_type = typename allocator_traits_type::template rebind_alloc<node_type>;`，或者写下面这个泛型打印函数时——就必须加上 `typename` 明确提醒编译器：

```cpp
template <typename Container>
void print_container(const Container& c) {
    for (typename Container::const_iterator it = c.begin(); it != c.end(); ++it) {
        std::cout << *it << ' ';
    }
    std::cout << '\n';
}
```

## 后日谈（Afterword）

之前写 `vector` 的时候，我们聊过一个叫“深层次的浅拷贝”的问题——`vector` 扩容时需要把旧数据整体挪到新空间，如果误用 `memcpy` 按字节拷贝管理着堆资源的对象，就会引发重复释放。这个问题在 `list` 里天然不存在：链表增长时只是独立申请新节点、改几个指针，老节点在内存里纹丝不动，既不会搬家，也不会让已有元素的迭代器失效。