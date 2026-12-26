---
title: "19.4 基于 SFINAE 的萃取"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 19 章目录</a><span>第 19 章 实现 traits</span></div>

# 19.4 基于 SFINAE 的萃取 {#194-基于-sfinae-的萃取}

<div class="chap-meta section-meta"><span>约 5406 字</span><span>阅读约 13 分钟</span></div>

SFINAE 原则（substitution failure is not an error，替换失败并非错误；见 8.4 节，原书第 129 页；15.7 节，原书第 284 页）针对的是这样一种情形：在模板实参推导期间形成非法的类型与表达式时，本来会出现错误（而这类错误会使程序非良构）；该原则把这些潜在的错失转变成单纯的推导失败，从而让重载解析有机会去选择另一个候选。SFINAE 最初的用意，只是在函数模板重载时避免出现这种虚假的失败；但除此之外，它还促成了一些了不起的编译期技术，可以判定某个特定的类型或表达式是否有效。借助这些技术，我们便能编写这样的萃取：例如判定某个类型是否具有某个特定成员、是否支持某个特定操作，或者是否是一个类。

基于 SFINAE 的萃取有两种主要做法：用 SFINAE 剔除函数重载，以及用 SFINAE 剔除偏特化。

## 19.4.1 用 SFINAE 剔除函数重载 {#1941-用-sfinae-剔除函数重载}

我们对基于 SFINAE 的萃取的第一次尝试，演示的是这项基本技术：把 SFINAE 与函数重载结合起来，查明某个类型是否可默认构造（default constructible）——也就是说，能否在不提供任何初始化值的情况下就创建该类型的对象。换言之，对给定的类型 `T`，像 `T()` 这样的表达式必须是有效的。

一个基本的实现看起来可能如下：

*traits/isdefaultconstructible1.hpp*

```cpp
#include "issame.hpp"

template<typename T>
struct IsDefaultConstructibleT {
  private:
    // test()：尝试为作为 U 传入的 T 替换对默认构造函数的调用：
    template<typename U, typename = decltype(U())>
      static char test(void*);
    // test() 的兜底版本：
    template<typename>
      static long test(...);
  public:
    static constexpr bool value
      = IsSameT<decltype(test<T>(nullptr)), char>::value;
};
```

用函数重载来实现基于 SFINAE 的萃取，通常的做法是声明两个名为 `test()`、返回类型不同的重载函数模板：

```cpp
template<...> static char test(void*);
template<...> static long test(...);
```

第一个重载被设计成：只有在所要的检查成功时，它才会匹配（至于这是如何做到的，我们将在下面讨论）。第二个重载是兜底（fallback）：[^12] 它总能匹配这次调用；不过，由于它是以“省略号”（即 vararg 形参）来匹配的，任何其他匹配都会比它更优先（见 C.2 节，原书第 682 页）。

我们的“返回值”`value` 取决于最终选中的是哪一个重载的 `test` 成员：

```cpp
static constexpr bool value
  = IsSameT<decltype(test<...>(nullptr)), char>::value;
```

如果选中的是第一个 `test()` 成员——它的返回类型是 `char`——那么 `value` 会被初始化为 `isSame<char,char>`，也就是 `true`。否则，它会被初始化为 `isSame<long,char>`，也就是 `false`。

现在，我们必须着手处理自己真正想要测试的那些具体性质。这里的目标是：当且仅当所要检查的条件成立时，第一个 `test()` 重载才是有效的。在本例中，我们想查明能否对传入的类型 `T` 构造一个对象（即默认构造）。为此，我们把 `T` 作为 `U` 传入，并为 `test()` 的第一个声明给出第二个无名（占位）模板实参，用一个当且仅当该转换有效时才有效的构造来初始化它。在本例中，我们所用的表达式只有在存在隐式或显式默认构造函数时才可能有效：`U()`。该表达式被 `decltype` 包裹起来，以便成为一个可用于初始化类型形参的有效表达式。

第二个模板形参无法被推导出来，因为没有传入与之对应的实参；我们也不会为它提供显式模板实参。因此，它总会被替换：如果替换失败，那么按照 SFINAE，`test()` 的那个声明就会被丢弃，于是只有兜底声明能够匹配这次调用。

因此，我们可以这样使用这个萃取：

```cpp
IsDefaultConstructibleT<int>::value  // 结果为 true

struct S {
  S() = delete;
};
IsDefaultConstructibleT<S>::value    // 结果为 false
```

注意，我们不能在第一个 `test()` 中直接使用模板形参 `T`：

```cpp
template<typename T>
struct IsDefaultConstructibleT {
  private:
    // 错误：test() 直接使用了 T：
    template<typename, typename = decltype(T())>
      static char test(void*);
    // test() 的兜底版本：
    template<typename>
      static long test(...);
```

然而这行不通。原因在于：对于任何 `T`，所有成员函数在任何时候都会被替换，因此对于一个不可默认构造的类型，代码会直接编译失败，而不是把第一个 `test()` 重载忽略掉。而一旦把类模板形参 `T` 传给函数模板形参 `U`，我们就只为第二个 `test()` 重载营造出一个特定的 SFINAE 语境。

```cpp
  public:
    static constexpr bool value
      = IsSameT<decltype(test<T>(nullptr)), char>::value;
};
```

### 基于 SFINAE 的萃取的替代实现策略 {#基于-sfinae-的萃取的替代实现策略}

基于 SFINAE 的萃取，早在 1998 年第一份 C++ 标准发布之前就已经可以实现。[^13] 这种做法的一贯关键，都在于声明两个返回类型不同的重载函数模板：

```cpp
template<...> static char test(void*);
template<...> static long test(...);
```

然而，最初发表的那种技术[^14]是用返回类型的大小来判定究竟选中了哪个重载的（当时还使用了 `0` 与 `enum`，因为 `nullptr` 与 `constexpr` 尚不可用）：

```cpp
enum { value = sizeof(test<...>(0)) == 1 };
```

在某些平台上，可能会出现 `sizeof(char)==sizeof(long)` 的情形。例如在数字信号处理器（digital signal processor，DSP）或早期的 Cray 机器上，所有整数基本类型的大小可能都相同。既然按定义 `sizeof(char)` 等于 1，那么在这些机器上，`sizeof(long)` 甚至 `sizeof(long long)` 也就都等于 1。

鉴于这一观察，我们希望确保 `test()` 各函数的返回类型在所有平台上都具有不同的大小。例如，在定义了

```cpp
using Size1T = char;
using Size2T = struct { char a[2]; };
```

或者

```cpp
using Size1T = char(&)[1];
using Size2T = char(&)[2];
```

之后，我们就可以把 `test()` 重载定义成这样：

```cpp
template<...> static Size1T test(void*);   // 检查用的 test()
template<...> static Size2T test(...);     // 兜底用的 test()
```

在这里，我们要么返回 `Size1T`，即大小为 1 的单个 `char`；要么返回由两个 `char` 组成的数组（的结构体），它在任何平台上大小都至少为 2。

使用这类做法之一的代码，至今仍然很常见。

另请注意，传给 `func()` 的调用实参是什么类型并不重要。唯一要紧的是：传入的实参是否匹配预期的类型。例如，你也可以把它定义成传入整数 42 的形式：

```cpp
template<...> static Size1T test(int);   // 检查用的 test()
template<...> static Size2T test(...);   // 兜底用的 test()
...
```

```cpp
enum { value = sizeof(test<...>(42)) == 1 };
```

### 把基于 SFINAE 的萃取做成谓词萃取 {#把基于-sfinae-的萃取做成谓词萃取}

正如 19.3.3 节（原书第 410 页）所介绍的，谓词萃取（predicate trait）返回一个布尔值，因此它应当返回一个派生自 `std::true_type` 或 `std::false_type` 的值。这样一来，我们也就一并解决了某些平台上 `sizeof(char)==sizeof(long)` 的问题。

为此，我们需要一个间接的 `IsDefaultConstructibleT` 定义。萃取本身应当派生自某个辅助类的 `Type`，由这个成员给出必需的基类。幸运的是，我们可以直接把相应的基类作为 `test()` 各重载的返回类型提供出来：

```cpp
template<...> static std::true_type test(void*);    // 检查用的 test()
template<...> static std::false_type test(...);     // 兜底用的 test()
```

这样一来，用于基类的 `Type` 成员就可以简单地声明为：

```cpp
using Type = decltype(test<FROM>(nullptr));
```

而 `IsSameT` 萃取也就不再需要了。

于是，改进后 `IsDefaultConstructibleT` 的完整实现如下：

*traits/isdefaultconstructible2.hpp*

```cpp
#include <type_traits>

template<typename T>
struct IsDefaultConstructibleHelper {
  private:
    // test()：尝试为作为 U 传入的 T 替换对默认构造函数的调用：
    template<typename U, typename = decltype(U())>
      static std::true_type test(void*);
    // test() 的兜底版本：
    template<typename>
      static std::false_type test(...);
  public:
    using Type = decltype(test<T>(nullptr));
};

template<typename T>
struct IsDefaultConstructibleT : IsDefaultConstructibleHelper<T>::Type {
};
```

现在，如果第一个 `test()` 函数模板有效，它就是被优先选中的那个重载；于是成员 `IsDefaultConstructibleHelper::Type` 由其返回类型 `std::true_type` 初始化。其结果是，`IsConvertibleT<...>` 派生自 `std::true_type`。

如果第一个 `test()` 函数模板无效，它就会因 SFINAE 而被禁用；此时 `IsDefaultConstructibleHelper::Type` 由 `test()` 兜底版本的返回类型，即 `std::false_type` 初始化。其效果是，`IsConvertibleT<...>` 这时派生自 `std::false_type`。

!!! note "注 19.4.1　原文中的 `IsConvertibleT`"
    上面两段原文均写作 `IsConvertibleT<...>`，与本段所定义的 `IsDefaultConstructibleT` 不符（`IsConvertibleT` 要到 19.5 节才引入）；从上下文看，这里应读作 `IsDefaultConstructibleT`。译文照录原文写法，以便与英文版对照。

## 19.4.2 用 SFINAE 剔除偏特化 {#1942-用-sfinae-剔除偏特化}

实现基于 SFINAE 的萃取的第二种做法，是使用偏特化。同样，我们仍以判定类型 `T` 是否可默认构造为例：

*traits/isdefaultconstructible3.hpp*

```cpp
#include "issame.hpp"
#include <type_traits>  // 定义 true_type 与 false_type

// 辅助模板：忽略任意数目的模板形参：
template<typename...> using VoidT = void;

// 主模板：
template<typename, typename = VoidT<>>
struct IsDefaultConstructibleT : std::false_type
{
};

// 偏特化（可能被 SFINAE 剔除）：
template<typename T>
struct IsDefaultConstructibleT<T, VoidT<decltype(T())>> : std::true_type
{
};
```

与上文为谓词萃取而改进过的 `IsDefaultConstructibleT` 版本一样，我们让一般情形派生自 `std::false_type`，因为在默认情况下，一个类型并没有成员 `size_type`。

!!! note "注 19.4.2　原文中的 `size_type`"
    此句原文提到 `size_type`，与本节判定“可默认构造”的主题并不相符；19.5 节的 `HasSizeTypeT` 示例中有完全相同的一句话，此处疑为误植。译文照录。

这里有趣的地方在于第二个模板实参：它默认取辅助模板 `VoidT` 的类型。正是它使我们能够给出这样的偏特化——其中可以使用任意数目的编译期类型构造。

在本例中，我们只需要一个构造：

```cpp
decltype(T())
```

用它来再次检查 `T` 的默认构造函数是否有效。如果对某个特定的 `T` 而言该构造无效，这一次 SFINAE 就会使整个偏特化被丢弃，于是我们退回主模板。反之，该偏特化就是有效的，并且会被优先选中。

C++17 中，C++ 标准库引入了与这里引入的类型 `VoidT` 相对应的类型萃取 `std::void_t<>`。在 C++17 之前，按上面的方式自行定义它可能是有益的，甚至还可以把它定义在命名空间 `std` 中，如下所示：[^15]

```cpp
#include <type_traits>

#ifndef __cpp_lib_void_t
namespace std {
  template<typename...> using void_t = void;
}
#endif
```

自 C++14 起，C++ 标准化委员会建议编译器和标准库通过定义约定好的特性宏（feature macro），来标明自己究竟实现了标准的哪些部分。这并不是符合标准的一项“要求”，但实现者通常会遵循这一建议，以便对用户有所帮助。[^16] 宏 `__cpp_lib_void_t` 正是建议用来表明某个库实现了 `std::void_t` 的宏，因此我们把上面的代码置于它的条件之下。

显然，这种定义类型萃取的方式，比第一种重载函数模板的做法看起来更为紧凑。但它要求我们具备在模板形参的声明内部表述该条件的能力。而使用带函数重载的类模板，则使我们能够利用额外的辅助函数或辅助类型。

## 19.4.3 用泛型 lambda 实现 SFINAE {#1943-用泛型-lambda-实现-sfinae}

无论采用哪种技术，定义萃取总少不了一些样板代码（boilerplate code）：要么重载并调用两个 `test()` 成员函数，要么实现多个偏特化。下面我们要展示的是，在 C++17 中如何把待检查的条件写在一个泛型 lambda 里，从而把这些样板代码降到最少。[^17]

首先，我们引入一个由两个嵌套的泛型 lambda 表达式构成的工具：

*traits/isvalid.hpp*

```cpp
#include <utility>

// 辅助工具：检查对 F f 与 Args... args 而言 f(args...) 是否有效：
template<typename F, typename... Args,
         typename = decltype(std::declval<F>()(std::declval<Args&&>()...))>
std::true_type isValidImpl(void*);

// 辅助工具被 SFINAE 剔除时的兜底版本：
template<typename F, typename... Args>
std::false_type isValidImpl(...);

// 定义一个 lambda：接受一个 lambda f，返回以 args 调用 f 是否有效
inline constexpr
auto isValid = [](auto f) {
                 return [](auto&&... args) {
                          return decltype(isValidImpl<decltype(f),
                                                       decltype(args)&&...
                                                      >(nullptr)){};
                        };
               };

// 辅助模板：把一个类型表示为一个值
template<typename T>
struct TypeT {
    using Type = T;
};

// 辅助模板：把一个类型包装成一个值
template<typename T>
constexpr auto type = TypeT<T>{};

// 辅助模板：在未求值语境中把包装后的类型解包
template<typename T>
T valueT(TypeT<T>);  // 无需定义
```

让我们从 `isValid` 的定义说起：它是一个 `constexpr` 变量，其类型是某个 lambda 的闭包类型。这个声明必然要使用占位符类型（我们代码中的 `auto`），因为 C++ 无法直接表示闭包类型。在 C++17 之前，lambda 表达式不能出现在常量表达式中，这就是这段代码只在 C++17 中才有效的原因。由于 `isValid` 具有闭包类型，因此它可以被调用（也就是说，可以像函数那样调用它）；但它返回的东西本身也是一个 lambda 闭包类型的对象，是由内层 lambda 表达式产生的。

在深入那个内层 lambda 表达式的细节之前，先来看 `isValid` 的一种典型用法：

```cpp
constexpr auto isDefaultConstructible
  = isValid([](auto x) -> decltype((void)decltype(valueT(x))()) {
            });
```

我们已经知道，`isDefaultConstructible` 具有 lambda 闭包类型；而且顾名思义，它是一个函数对象，用来检查“某个类型可默认构造”这一特征（其中的原因我们将在下文中看到）。换句话说，`isValid` 是一个**萃取工厂**（traits factory）：一种根据其实参生成“特征检查”对象的组件。

辅助变量模板 `type` 使我们能够把一个类型表示为一个值。由此得到的值 `x`，可以用 `decltype(valueT(x))` 还原成原来的类型[^18]，而这正是上面传给 `isValid` 的 lambda 中所做的事。如果提取出来的那个类型不可默认构造，那么 `decltype(valueT(x))()` 就是无效的，这时我们要么得到一个编译错误，要么某个相关联的声明会被“SFINAE 剔除”（后一种效果正是我们借助 `isValid` 定义的细节所达到的）。

`isDefaultConstructible` 可以这样使用：

```cpp
isDefaultConstructible(type<int>)   // true（int 可默认构造）
isDefaultConstructible(type<int&>)  // false（引用不可默认构造）
```

为了看清各部分是如何协同工作的，请考虑：当 `isValid` 的形参 `f` 绑定到 `isDefaultConstructible` 定义中所指定的那个泛型 lambda 实参时，`isValid` 中的内层 lambda 表达式会变成什么样子。在 `isValid` 的定义中做这一替换，我们得到的等价物是：[^19]

```cpp
constexpr auto isDefaultConstructible
  = [](auto&&... args) {
      return decltype(
               isValidImpl<
                    decltype([](auto x)
                                -> decltype((void)decltype(valueT(x))())),
                    decltype(args)&&...
               >(nullptr)){};
    };
```

回看上面 `isValidImpl()` 的第一个声明，可以看到它包含一个形如

```cpp
decltype(std::declval<F>()(std::declval<Args&&>()...))>
```

上述形式的默认模板实参，它试图用传给 `isDefaultConstructible` 的各实参类型（`decltype(args)&&...`）的值，去调用类型为其第一个模板实参的那个值——而该类型正是 `isDefaultConstructible` 定义中那个 lambda 的闭包类型。由于该 lambda 只有一个形参 `x`，`args` 只能展开为一个实参；在我们上面那些 `static_assert` 示例中，这个实参的类型是 `TypeT<int>` 或 `TypeT<int&>`。在 `TypeT<int&>` 的情形下，`decltype(valueT(x))` 是 `int&`，这使 `decltype(valueT(x))()` 无效，于是 `isValidImpl()` 第一个声明中默认模板实参的替换就失败了，并被 SFINAE 剔除。这样就只剩下第二个声明（否则它会是较差的匹配），它产生一个 `false_type` 值。总体上，当传入 `type<int&>` 时，`isDefaultConstructible` 产生 `false_type`；反之，若传入 `type<int>`，替换不会失败，`isValidImpl()` 的第一个声明被选中，于是产生一个 `true_type` 值。

回想一下，要让 SFINAE 起作用，替换必须发生在被替换模板的立即上下文（immediate context）之中。在本例中，被替换的模板是 `isValidImpl` 的第一个声明，以及传给 `isValid` 的那个泛型 lambda 的调用运算符。因此，待测的那个构造必须出现在该 lambda 的返回类型中，而不能出现在它的函数体里！

我们的 `isDefaultConstructible` 萃取与此前的萃取实现有一点不同：它要求以函数式调用来使用，而不是指定模板实参。这可以说是一种更可读的记法，但先前那种风格同样也能做到：

```cpp
template<typename T>
using IsDefaultConstructibleT
 = decltype(isDefaultConstructible(std::declval<T>()));
```

不过，由于这是一个传统的模板声明，它只能出现在命名空间作用域里；而 `isDefaultConstructible` 的定义，则完全可以设想写在块作用域中。

到目前为止，这种技术也许并不显得有吸引力；因为无论实现中所涉及的两个表达式，还是使用风格，都比先前的技术更复杂。然而，一旦 `isValid` 就位并被理解，许多萃取就只需一个声明便能实现。例如，检查能否访问名为 `first` 的成员，就相当简洁（完整示例见 19.6.4 节，原书第 438 页）：

```cpp
constexpr auto hasFirst
  = isValid([](auto x) -> decltype((void)valueT(x).first) {
            });
```

## 19.4.4 对 SFINAE 友好的萃取 {#1944-对-sfinae-友好的萃取}

一般而言，一个类型萃取应当能够回答某个特定的询问，而不致使程序变成非良构。基于 SFINAE 的萃取解决这一问题的办法是：把潜在的问题小心地困在 SFINAE 语境之内，从而把这些本会成为错误的情况转成否定结果。

然而，前文给出的一些萃取（例如 19.3.4 节，原书第 413 页所描述的 `PlusResultT` 萃取）在有错误出现时表现不佳。回忆该节中 `PlusResultT` 的定义：

*traits/plus2.hpp*

```cpp
#include <utility>

template<typename T1, typename T2>
struct PlusResultT {
  using Type = decltype(std::declval<T1>() + std::declval<T2>());
};

template<typename T1, typename T2>
using PlusResult = typename PlusResultT<T1, T2>::Type;
```

在这个定义中，`+` 被用在一个不受 SFINAE 保护的位置上。因此，如果程序试图对那些没有合适 `+` 运算符的类型求值 `PlusResultT`，那么仅仅是对 `PlusResultT` 本身的求值，就会让整个程序变成非良构（ill-formed）——正如下面这个尝试：为两个不相关类型 `A` 与 `B` 的数组相加而声明返回类型。[^20]

```cpp
template<typename T>
class Array {
  ...
};

// 为不同元素类型的数组声明 +
template<typename T1, typename T2>
Array<typename PlusResultT<T1, T2>::Type>
operator+ (Array<T1> const&, Array<T2> const&);
```

显然，如果没有为数组元素定义相应的 `operator +`，那么在这里使用 `PlusResultT<>` 就会导致错误。

```cpp
class A {
};
class B {
};

void addAB(Array<A> arrayA, Array<B> arrayB) {
  auto sum = arrayA + arrayB;  // 错误：在实例化 PlusResultT<A, B> 时失败……
}
```

真正的实际问题并不在于这种失败会发生在这种明显非良构的代码上（根本没有办法把 `A` 的数组加到 `B` 的数组上），而在于它发生在 `operator+` 的模板实参推导期间，深藏在 `PlusResultT<A,B>` 的实例化之中。

这会带来一个值得注意的后果。它意味着，即使我们另外为 `A` 与 `B` 数组的相加添加一个特定的重载，程序仍然可能编译失败，因为 C++ 并没有规定：当另一个重载更合适时，函数模板中的那些类型是否真的会被实例化。

```cpp
// 为不同元素类型的数组声明泛型的 +
template<typename T1, typename T2>
Array<typename PlusResultT<T1, T2>::Type>
operator+ (Array<T1> const&, Array<T2> const&);

// 为具体类型重载 +
Array<A> operator+(Array<A> const& arrayA, Array<B> const& arrayB);

void addAB(Array<A> const& arrayA, Array<B> const& arrayB) {
  auto sum = arrayA + arrayB;  // 错误？：取决于编译器是否
                               // 实例化 PlusResultT<A,B>
}
```

如果编译器能够在不对 `operator+` 的第一个（模板）声明做推导和替换的前提下，就判定后一个声明是更好的匹配，那么它就会接受这段代码。

然而，当我们对一个函数模板候选做推导和替换时，实例化某个类模板的定义期间所发生的一切，都不属于该函数模板替换的立即上下文（immediate context）。SFINAE 并不能保护我们免于在那里尝试形成无效的类型或表达式。于是，程序不会仅仅丢弃这个函数模板候选，而是会立刻报出错误，因为我们在 `PlusResultT<>` 内部试图对类型 `A` 与 `B` 的两个元素调用 `operator+`：

```cpp
template<typename T1, typename T2>
struct PlusResultT {
  using Type = decltype(std::declval<T1>() + std::declval<T2>());
};
```

要解决这个问题，我们必须让 `PlusResultT` 对 SFINAE 友好（SFINAE-friendly）。也就是说，要让它在 `decltype` 表达式非良构时也能给出一份合适的定义，从而变得更加稳健。

仿照上一节描述的 `HasLessT` 的例子，我们定义一个 `HasPlusT` 萃取，用来检测给定的类型是否存在合适的 `+` 运算：

*traits/hasplus.hpp*

```cpp
#include <utility>      // 用于 declval
#include <type_traits>  // 用于 true_type、false_type 和 void_t

// 主模板：
template<typename, typename, typename = std::void_t<>>
struct HasPlusT : std::false_type
{
};

// 偏特化（可能被 SFINAE 剔除掉）：
template<typename T1, typename T2>
struct HasPlusT<T1, T2, std::void_t<decltype(std::declval<T1>()
                                              + std::declval<T2>())>>
 : std::true_type
{
};
```

如果它给出 `true` 结果，`PlusResultT` 就可以沿用既有的实现；否则，`PlusResultT` 就需要一个安全的默认处理。对于在一组模板实参上没有任何有意义结果的萃取来说，最好的默认处理就是根本不提供成员 `Type`。这样一来，如果该萃取被用在 SFINAE 语境中——例如上面数组 `operator+` 模板的返回类型——缺失的成员 `Type` 就会使模板实参推导失败，而这恰恰是数组 `operator+` 模板所期望的行为。

下面这个 `PlusResultT` 的实现提供了这种行为：

*traits/plus3.hpp*

```cpp
#include "hasplus.hpp"

template<typename T1, typename T2, bool = HasPlusT<T1, T2>::value>
struct PlusResultT {         // 主模板，在 HasPlusT 给出 true 时使用
  using Type = decltype(std::declval<T1>() + std::declval<T2>());
};

template<typename T1, typename T2>
struct PlusResultT<T1, T2, false> {  // 偏特化，在其他情况下使用
};
```

在这个版本的 `PlusResultT` 中，我们增加了一个带默认实参的模板形参，由它判定前两个形参是否支持加法，判定的依据就是上面那个 `HasPlusT` 萃取。随后，我们针对该额外形参取 `false` 的情形偏特化 `PlusResultT`；这份偏特化的定义中一个成员也没有，从而避免了前面描述的那些问题。对于支持加法的情形，默认实参求值为 `true`，主模板被选中，其中带有我们既有的 `Type` 成员定义。这样我们就履行了约定：`PlusResultT` 只在 `+` 运算确实良构时才提供结果类型。（注意，新增的这个模板形参永远不应被显式指定模板实参。）

再来看 `Array<A>` 与 `Array<B>` 的相加。采用了最新的 `PlusResultT` 模板实现之后，`PlusResultT<A,B>` 的实例化将不再有 `Type` 成员，因为 `A` 与 `B` 的值不可相加。因此，数组 `operator+` 模板的返回类型无效，SFINAE 会把该函数模板从候选中剔除。于是，专用于 `Array<A>` 与 `Array<B>` 的那个重载版 `operator+` 就会被选中。

作为一条一般的设计原则：只要给定的模板实参是合理的输入，萃取模板在实例化时就不应该失败。而通常的做法，是把相应的检查做两遍：1. 一遍用来查明该运算是否有效；2. 一遍用来计算它的结果。我们在 `PlusResultT` 中已经见到这一点：我们调用 `HasPlusT<>`，来查明 `PlusResultImpl<>` 中对 `operator+` 的调用是否有效。

让我们把这条原则应用到 19.3.1 节（原书第 401 页）介绍的 `ElementT` 上：它从容器类型产生元素类型。同样，由于答案依赖于某个（容器）类型具有成员类型 `value_type`，主模板应当只在容器类型确实拥有这样的 `value_type` 成员时，才尝试定义成员 `Type`：

```cpp
template<typename C, bool = HasMemberT_value_type<C>::value>
struct ElementT {
  using Type = typename C::value_type;
};

template<typename C>
struct ElementT<C, false> {
};
```

让萃取对 SFINAE 友好的第三个例子，见 19.7.2 节（原书第 444 页）：在那里，`IsNothrowMoveConstructibleT` 必须先检查是否存在移动构造函数，然后才能检查它是否声明为 `noexcept`。

[^12]: 兜底声明有时可以是一个普通的成员函数声明，而不必是成员函数模板。

[^13]: 不过，当时的 SFINAE 规则更为有限：当模板实参的替换产生了畸形的类型构造（例如 `T::X`，其中 `T` 为 `int`）时，SFINAE 会按预期生效；但如果替换产生的是一个无效表达式（例如 `sizeof(f())`，其中 `f()` 返回 `void`），SFINAE 并不会介入，而是立即报错。

[^14]: 本书第 1 版也许是这一技术的第一个出处。

[^15]: 在命名空间 `std` 内部定义 `void_t` 在形式上是不合法的：不允许用户代码向命名空间 `std` 添加声明。在实践中，目前没有编译器强制实施这一限制，它们的行为也不会出人意料（标准指出，这样做会导致“未定义行为”，而这意味着任何事情都可能发生）。

[^16]: 在撰写本书时，Microsoft Visual C++ 就是那个不幸的例外。

[^17]: 感谢 Louis Dionne 指出本节所描述的技术。

[^18]: 这对极为简单的辅助模板是一项基础技术，它正位于 Boost.Hana 之类高级库的核心位置！

[^19]: 这段代码并非合法的 C++，因为出于编译器实现技术上的原因，lambda 表达式不能直接出现在 `decltype` 的操作数中；但其含义是清楚的。

[^20]: 为简单起见，返回值只用了 `PlusResultT<T1,T2>::Type`。在实践中，返回类型还应当用 `RemoveReferenceT<>` 与 `RemoveCVT<>` 计算得到，以免返回引用。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../193-类型函数/"><span>上一页 <span aria-hidden="true">←</span></span><strong>19.3 类型函数</strong></a>
<a class="section-pager__link section-pager__next" href="../195-isconvertiblet/"><span>下一页 <span aria-hidden="true">→</span></span><strong>19.5 IsConvertibleT</strong></a>
</nav>
