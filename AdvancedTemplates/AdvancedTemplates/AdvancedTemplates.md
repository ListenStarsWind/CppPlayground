# AdvancedTemplates

标题全部改为中文简体

下面我们说说模版的进阶用法。

## Non-Type Template Parameters

我们先写一个静态栈

```cpp
#define N 10

template<class T>
class stack
{
public:
	T _a[N];
};
```

这样写肯定是不行的，比如现在要实现两个 static stack 【静态栈】，一个要求可以容纳1000个元素，另一个只要10个元素。为此，C++允许模版参数可以是非类型的常整型家族对象。

```CPP
template<class T, size_t N>
class stack
{
public:
	T _a[N];
};

int main()
{
	stack<int, 10>s1;
	stack<double, 1000>s2;
	return 0;
}
```

后面这些标准引发的新变化就先不要说了, 仅仅停留在语序非类型模板参数使用整形家族这个层面

注意，前面也说了，必须传常量，或者常属性的量，理由也很明显，变量编译时是不确定的，那怎么实例化这个类模版？

本来，非类型模版参数只能是整型家族里的：无符号整型，短整型，长整型，整型······，但C++20放开了标准，使得其可以支持其它类型的模版参数。(可以保留语言标准的查看方式, 但是具体变化有很多东西没讲, 所以统一往后移动, 目前只说对于非类型模板参数使用整形家族没有问题.)

现在我使用的是C++14。可以通过【右键项目】->【属性】->【配置】查看并修改，不建议使用过新的标准，可能会产生适配问题。(建议过时了, 现在 20 已经成熟了, 主力我记得是 17 , 14 都过时了)

![image-20241107111930501](https://img.mdwind.online/md/202411071119128.png)

![image-20241107111952988](https://img.mdwind.online/md/202411071119485.png)

![image-20241107112133880](https://img.mdwind.online/md/202411071121287.png)

![image-20241107112151463](https://img.mdwind.online/md/202411071121514.png)

![image-20241107112220007](https://img.mdwind.online/md/202411071122497.png)

![image-20241107112245297](https://img.mdwind.online/md/202411071122333.png)

好的, 我看了一下, VS2026 现在默认的就是 C++20, 那好的, 我们直接向 20 看齐

![](https://img.mdwind.online/img/20261031193647860.png)

不, 我看了一下, 有些不能讲, 我们会把语言标准变化的这部分统一放到 后续专门谈及的文章中

C++20 对非类型模板参数（Non-Type Template Parameter，NTTP）的扩展相当重要。最核心的变化是：非类型模板参数不再局限于整数、枚举、指针等类型，还可以使用浮点数，以及符合特定条件的类类型。

这意味着我们可以直接把一个对象的值作为模板实参，甚至把字符串、数组和 Lambda 表达式包装成编译期模板参数。

cppreference.com+1

## 一、直接使用浮点数作为模板参数

C++17 及以前，下面这种写法是不允许的：

```
template <double N>
struct Value {
    static constexpr double value = N;
};
```

C++20 开始可以直接实例化：

```
Value<3.14> a;
Value<2.5> b;
```

`Value<3.14>` 和 `Value<2.5>` 是两个不同的类型。

当然，模板实参仍然必须满足编译期常量表达式的要求。不能直接把普通运行时变量作为模板实参。

## 二、允许将类对象作为模板参数

这是 C++20 最有价值的扩展之一。

例如：

```
struct Point {
    int x;
    int y;
};

template <Point P>
struct Position {
    static constexpr int sum = P.x + P.y;
};

int main() {
    Position<{10, 20}> a;
    Position<{30, 40}> b;
}
```

这里的 `P` 是一个 `Point` 类型的非类型模板参数。

对于 `Position<{10, 20}>`，编译器知道 `P.x` 是 `10`，`P.y` 是 `20`。

而且：

```
Position<{10, 20}> a;
Position<Point{10, 20}> b;
```

这两个对象具有相同的类型，因为对应的模板实参等价。

不过，C++20 并未允许任意类类型作为模板参数。它要求类满足**结构类型（structural type）**的条件。

简单来说，对于普通类类型，主要有以下限制：

- 必须是字面值类类型（literal class type）。

- 所有基类和非静态数据成员都必须是 `public`。

- 非静态数据成员不能使用 `mutable`。

- 基类和非静态数据成员的类型也必须符合结构类型要求，或者是这种类型的数组。

因此，下面这种类就不能直接作为非类型模板参数：

```
class Point {
private:
    int x;
    int y;
};
```

这里即使提供了公开的 `constexpr` 构造函数，也不会让两个私有成员满足结构类型的要求。

## 三、使用 `std::array` 作为模板实参

既然 C++20 允许符合条件的类类型，那么标准库中的 `std::array` 也可以参与进来。

```
#include <array>

template <std::array<int, 3> Arr>
struct Data {
    static constexpr int sum =
        Arr[0] + Arr[1] + Arr[2];
};

int main() {
    Data<std::array{10, 20, 30}> a;

    static_assert(decltype(a)::sum == 60);
}
```

这个例子说明，一组编译期数据可以直接成为模板实参。

C++20 还支持一种新的写法：

```
template <std::array Arr>
struct Data {
    static constexpr auto size = Arr.size();
};
```

实例化时：

```
Data<std::array{1, 2, 3}> a;
Data<std::array{1.0, 2.0}> b;
```

编译器可以根据模板实参推导 `std::array` 自身的模板参数。

这里的 `template<std::array Arr>` 仍然声明的是一个非类型模板参数，`Arr` 代表一个数组对象的值。

## 四、让字符串成为模板实参

这是类类型扩展带来的一个很有意思的用法。

C++20 仍然不允许这样直接使用字符串字面量：

```
template <const char* Str>
struct Name {};

Name<"hello"> a; // 错误
```

但是，我们可以自己定义一个符合结构类型要求的字符串包装类：

```
#include <cstddef>

template <std::size_t N>
struct FixedString {
    char data[N];

    constexpr FixedString(const char (&str)[N]) {
        for (std::size_t i = 0; i < N; ++i) {
            data[i] = str[i];
        }
    }
};

template <FixedString Str>
struct Name {};
```

现在就可以写：

```
Name<"hello"> a;
Name<"world"> b;
```

这里编译器会根据字符串字面量构造 `FixedString`，并将其作为模板实参。

甚至字符串的具体内容也会参与类型区分：

```
Name<"hello"> a;
Name<"hello"> b; // 与 a 类型相同
Name<"world"> c; // 与 a 类型不同
```

这种技术通常称为编译期字符串（compile-time string），能够用于编译期标识符、编译期字符串处理等场景。

注意，这并不意味着 `std::string` 在 C++20 中也可以直接作为非类型模板参数。它不满足 C++20 对结构类型的要求。

## 五、Lambda 表达式也能成为模板实参

C++20 还允许没有捕获的 Lambda 表达式对应的闭包类型成为非类型模板参数类型。

例如：

```
template <auto Func>
struct Calculator {
    static int Run(int x) {
        return Func(x);
    }
};

int main() {
    int result = Calculator<[](int x) {
        return x * 2;
    }>::Run(10);
}
```

`result` 的值是 `20`。

这里需要区分两个标准版本：

`template<auto Func>` 这种让编译器推导非类型模板参数类型的写法，从 C++17 就已经存在。

但是，把上面这种无捕获 Lambda 表达式直接作为模板实参，是 C++20 才支持的用法。

带捕获的 Lambda 表达式通常不能这样使用，因为其闭包类型不满足这里要求的结构类型条件。

## 六、使用 Concept 限制非类型模板参数

C++20 引入了 Concept，也可以用它约束非类型模板参数的类型。

例如：

```
#include <concepts>

template <std::integral auto N>
struct Value {
    static constexpr auto value = N;
};

int main() {
    Value<10> a;     // 正确
    Value<10L> b;    // 正确
    // Value<3.14> c; // 错误
}
```

`std::integral auto N` 表示让编译器推导 `N` 的类型，同时要求推导出的类型满足 `std::integral`。

这种约束也可以用于浮点数：

```
template <std::floating_point auto N>
struct Value {};
```

从而限制模板只接受浮点类型的编译期常量。

## C++17 与 C++20 的主要区别

| 用法                                    | C++17                | C++20 |
| --------------------------------------- | -------------------- | ----- |
| `template<int N>`                       | 支持                 | 支持  |
| `template<auto N>`                      | 支持                 | 支持  |
| `template<double N>`                    | 不支持               | 支持  |
| `template<Point P>`（符合结构类型要求） | 不支持               | 支持  |
| `template<std::array Arr>`              | 不支持               | 支持  |
| 使用包装后的编译期字符串                | 不支持这种类对象实参 | 支持  |
| 无捕获 Lambda 直接作为模板实参          | 不支持               | 支持  |
| 使用 Concept 约束非类型模板参数         | 不支持               | 支持  |

这些示例均已使用 GCC 和 Clang 的 C++20 模式检查过语法。

如果从语言设计的角度理解，C++20 的关键突破是把非类型模板参数的取值范围，从相对简单的值进一步扩展到符合结构类型要求的对象值。

而它为什么要限制类的成员可见性、为什么不能随便使用 `std::string`，又涉及一个更根本的问题：编译器必须能够判断两个模板实参是否等价，从而决定它们是否表示同一个模板特化。

这也是 C++20 在设计类类型非类型模板参数时，最终选择结构类型规则的重要原因。

Open Standards+1

-------------

array 和 STL 有一定关系, 但是可以经过解释, 引导接入文章, 比如, 我们之前明确说过运算符重载机制, 所以 [] 只要稍微提一下就行了, 这里明显是学完 vector 之后写的, 我们可以稍微改一下口吻, 变成之后要学的

顺便说说容器array。

![image-20241107112827142](https://img.mdwind.online/md/202411071128197.png)

array是一个没什么用的静态数组，其设计目的似乎是为了解决C中数组的越界问题

```cpp
int arr[10] = {0};
arr[15] = 6;
```

C没有强制规定编译器对数组进行范围检查，因此有些编译器可能真的能把这段代码编译成功。

C++强制规定array，可以进行范围检查，比如在`[]`重载的时候。不过没什么用，因为array似乎也就这一个优点了。而且，既然都有vector了，为什么要有array。

我们在位图将会重新遇到非类型模版参数。

## Class Template Specialization

目前的模板特化原文稍微涉及到 STL , C++ 内存管理, 好吧, 我们说不了了, STL 可以尝试绕过, 内存管理在绕就受不了了, 决定还是 依据之前的时间线, 在内存管理, STL 之后再说模板特化

模版可以进行特化，所谓特化，就是针对某些类型，对模版进行特别处理。

模版特化分为两种，完全特化和偏特化。

所谓完全特化就是完全针对某个类型，语法格式如下

```cpp
#include<iostream>

using namespace std;

template<class T1, class T2>
class Date
{
public:
	Date() { cout << "T1 and T2" << endl; };
private:
	T1 _a;
	T2 _b;
};

template<>
class Date<int, double>
{
public:
	Date() { cout << "int and double" << endl; };
};

int main()
{
	Date<double, int>();
	Date<int, double>();

	return 0;
}
```

![image-20241107120026124](https://img.mdwind.online/md/202411071200236.png)

接下来我们回顾一个问题，当容器内的元素为指针时，我们期望其元素进行大小比较时，比较指针指向的数据

```cpp
#include<iostream>
#include<queue>

using namespace std;


class Date
{
public:
	Date(int year = 1900, int month = 1, int day = 1)
		: _year(year)
		, _month(month)
		, _day(day)
	{}
	bool operator<(const Date& d)const
	{
		return (_year < d._year) ||
			(_year == d._year && _month < d._month) ||
			(_year == d._year && _month == d._month && _day < d._day);
	}
	bool operator>(const Date& d)const
	{
		return (_year > d._year) ||
			(_year == d._year && _month > d._month) ||
			(_year == d._year && _month == d._month && _day > d._day);
	}

	friend ostream& operator<<(ostream& _cout, const Date& d);

private:
	int _year;
	int _month;
	int _day;
};

ostream& operator<<(ostream& _cout, const Date& d)
{
	_cout << d._year << "-" << d._month << "-" << d._day;
	return _cout;
}


void test2()
{
	priority_queue<Date*, vector<Date*>, greater<Date*>> q1;
	q1.push(new Date(2018, 10, 29));
	q1.push(new Date(2018, 10, 28));
	q1.push(new Date(2018, 10, 30));
	cout << *q1.top() << endl;
}

int main()
{
	test2();
	return 0;
}
```

在priority_queue里，我们用仿函数解决了这个问题，其实用模版完全特化也可以这样解决。

```cpp
template<>
class greater<Date*>
{
public:
	bool operator()(const Date* p1, const Date* p2)
	{
		return *p1 > *p2;
	}
};

void test2()
{
	priority_queue<Date*, vector<Date*>, greater<Date*>> q1;
	q1.push(new Date(2018, 10, 29));
	q1.push(new Date(2018, 10, 28));
	q1.push(new Date(2018, 10, 30));
	cout << *q1.top() << endl;
}
```

![image-20241107121414138](https://img.mdwind.online/md/202411071214196.png)

偏特化就是不完全特化，它分两种，一是模版参数有多个时，把其中的一个参数完全固定；二是将参数限制在某些类型中，比如指针，引用，亦或者多个参数前一个是指针，后一个是引用。

```cpp
template<>
class greater<Date*>
{
public:
	bool operator()(const Date* p1, const Date* p2)
	{
		return *p1 > *p2;
	}
};

template<class T>
class greater<T*>
{
public:
	bool operator()(const T* p1, const T* p2)
	{
		return *p1 > *p2;
	}
};

void test2()
{
	priority_queue<Date*, vector<Date*>, greater<Date*>> q1;
	q1.push(new Date(2018, 10, 29));
	q1.push(new Date(2018, 10, 28));
	q1.push(new Date(2018, 10, 30));
	cout << *q1.top() << endl;

	priority_queue<int*, vector<int*>, greater<int*>> q2;
	q2.push(new int(5));
	q2.push(new int(2));
	q2.push(new int(7));
	cout << *q2.top() << endl;

}
```

![image-20241107122431497](https://img.mdwind.online/md/202411071224560.png)

```cpp
#include<iostream>

using namespace std;

template<class T1, class T2>
class Date
{
public:
	Date() { cout << "T1 and T2" << endl; };
private:
	T1 _a;
	T2 _b;
};

template<>
class Date<int, double>
{
public:
	Date() { cout << "int and double" << endl; };
};

template<class T>
class Date<T, double>
{
public:
	Date() { cout << "T and double" << endl; };
};


int main()
{
	Date<double, int>();
	Date<int, double>();
	Date<double, double>();
	return 0;
}
```

![image-20241107123001147](https://img.mdwind.online/md/202411071230198.png)

------------

我们上面所说的特化都是针对类模版的，接下来我们稍微提及一下函数模版的特化，之所以说是提及，是因为它有些缺陷，因此在实践中很少使用。

```cpp
template<class T>
bool Less(T left, T right)
{
	return left < right;
}

template<>
bool Less<Date*>(Date* left, Date* right)
{
	return *left < *right;
}

void test3()
{
	Date* p1 = new Date(2024, 11, 10);
	Date* p2 = new Date(2024, 11, 9);
	std::cout << Less(p1, p2) << std::endl;
}
```

![image-20241110093006727](https://img.mdwind.online/md/202411100930790.png)

为什么说有缺陷呢？因为函数模版一般都不是上面的写法，而是下面的写法

```cpp
template<class T>
bool Less(const T& left, const T& right)
{
	return left < right;
}
```

在这种情况下，模板参数使用常引用来避免拷贝并保护对象不被修改。然而，这样的实现导致了模板特化时的问题：

```cpp
template<>
bool Less<Date*>(const Date*& left, const Date*& right)
{
	return *left < *right;
}
```

指针也可以被引用，所以编译器认为`const Date*&`是一个引用，它引用了`const Date*`；换言之，`const`被错误修饰了，编译器误认为`const`修饰的是指针，而不是我们所期望的引用。此时就会产生一些问题：比如`Less`前面特化的类型是`Date*`，但后面引用的类型是`const Date*`，也就是说`const Date*`充当了`T`的位置，但原模版的`T`前面还要有`const`，模版特化和模版原型对不上了。

需要这样写

```cpp
template<>
bool Less<Date*>(Date* const & left, Date* const & right)
{
	return *left < *right;
}
```

太难看了，所以我们很少会用函数模版特化，特别是在涉及到指针和引用的组合时。

-----------------------------------

当然，函数模板特化的问题是有解决方案的。实际上，我们完全可以通过编写具体的函数来避免这些问题。编译器在解析函数调用时，会优先查找匹配的具体函数，只有在没有找到合适的具体函数时，才会尝试实例化模板。因此，编写一个具体的函数可以解决特化时的匹配问题。

例如，我们可以直接定义如下具体函数：

```cpp
bool Less(Date* & left, Date* & right)
{
	return *left < *right;
}
```

在这里，我们直接去掉了 `const` 修饰，因为这是一个具体函数，不需要遵循模板函数的形式。这样，编译器在调用 `Less` 时会优先匹配此具体实现，而不会再实例化模板版本。这种方式不仅避免了模板特化带来的复杂性，还能保持代码的清晰和易于维护。

# end