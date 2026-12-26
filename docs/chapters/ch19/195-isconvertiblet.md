---
title: "19.5 IsConvertibleT"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 19 章目录</a><span>第 19 章 实现 traits</span></div>

# 19.5 IsConvertibleT {#195-isconvertiblet}

<div class="chap-meta section-meta"><span>约 1136 字</span><span>阅读约 3 分钟</span></div>

细节很重要。也正因如此，基于 SFINAE 的萃取在实践中，其一般做法可能会变得更为复杂。让我们通过定义一个萃取来说明这一点：该萃取判定某个给定类型能否转换为另一个给定类型——例如当我们期待某个基类或它的某个派生类时。`IsConvertibleT` 萃取给出的正是能否把传入的第一个类型转换为传入的第二个类型：

*traits/isconvertible.hpp*

```cpp
#include <type_traits>  // 用于 true_type 和 false_type
#include <utility>      // 用于 declval

template<typename FROM, typename TO>
struct IsConvertibleHelper {
  private:
    // test() 尝试对作为 F 传入的 FROM 调用辅助函数 aux(TO)：
    static void aux(TO);
    template<typename F, typename T,
             typename = decltype(aux(std::declval<F>()))>
      static std::true_type test(void*);
    // test() 的兜底版本：
    template<typename, typename>
      static std::false_type test(...);
  public:
    using Type = decltype(test<FROM>(nullptr));
};

template<typename FROM, typename TO>
struct IsConvertibleT : IsConvertibleHelper<FROM, TO>::Type {
};

template<typename FROM, typename TO>
using IsConvertible = typename IsConvertibleT<FROM, TO>::Type;

template<typename FROM, typename TO>
constexpr bool isConvertible = IsConvertibleT<FROM, TO>::value;
```

这里我们采用的是 19.4.1 节（原书第 416 页）介绍的函数重载办法。也就是说，在一个辅助类内部，我们声明两个名为 `test()` 的重载函数模板，它们的返回类型不同；然后为所得萃取的基类声明一个 `Type` 成员：

```cpp
template<...> static std::true_type test(void*);
template<...> static std::false_type test(...);

...

using Type = decltype(test<FROM>(nullptr));

...

template<typename FROM, typename TO>
struct IsConvertibleT : IsConvertibleHelper<FROM, TO>::Type {
};
```

和通常一样，第一个 `test()` 重载被设计为只在所请求的检查成功时才匹配，而第二个重载则是兜底。因此，我们的目标是让第一个 `test()` 重载当且仅当类型 `FROM` 可转换为类型 `TO` 时才有效。为此，我们同样给 `test` 的第一个声明加上一个哑（未命名）模板实参（dummy template argument），其初始化所用的构造当且仅当该转换有效时才有效。这个模板形参无法被推导，我们也不会为它提供显式模板实参。因此，它会被替换；一旦替换失败，`test()` 的那个声明就会被丢弃。

再次注意，下面这种写法行不通：

```cpp
static void aux(TO);
template<typename = decltype(aux(std::declval<FROM>()))>
  static char test(void*);
```

在这里，当这个成员函数模板被解析时，`FROM` 与 `TO` 已经完全确定。因此，对于那些转换无效的类型对（例如 `double*` 与 `int*`），错误会被立刻触发——在任何对 `test()` 的调用之前，因而也在任何 SFINAE 语境之外。

正因如此，我们引入 `F` 作为一个特定的成员函数模板形参：

```cpp
static void aux(TO);
template<typename F, typename = decltype(aux(std::declval<F>()))>
  static char test(void*);
```

并在 `value` 初始化处出现的那个 `test()` 调用中，把 `FROM` 类型作为显式模板实参提供：

```cpp
static constexpr bool value
  = isSame<decltype(test<FROM>(nullptr)), char>;
```

要注意，19.3.4 节（原书第 415 页）介绍的 `std::declval` 在这里如何被用来产生一个值，而又不调用任何构造函数。如果该值可转换为 `TO`，那么对 `aux()` 的调用就是有效的，`test()` 的这个声明也就能够匹配。否则就会发生 SFINAE 失败，只剩兜底的那个 `test()` 版本仍然可用。

因此，我们可以这样使用这个萃取：

```cpp
IsConvertibleT<int, int>::value                  // 给出 true
IsConvertibleT<int, std::string>::value          // 给出 false
IsConvertibleT<char const*, std::string>::value  // 给出 true
IsConvertibleT<std::string, char const*>::value  // 给出 false
```

### 处理特殊情况 {#处理特殊情况}

`IsConvertibleT` 目前还没有正确处理三种情况：1. 转为数组类型的转换应当总是给出 `false`，但在我们的代码里，`aux()` 声明中类型为 `TO` 的形参会直接退化为指针类型，从而对某些 `FROM` 类型给出“true”的结果。2. 转为函数类型的转换应当总是给出 `false`，但与数组的情形一样，我们的实现只是把它们当作退化后的类型来处理。3. 转换为（带 `const`/`volatile` 限定的）`void` 类型应当给出 `true`。遗憾的是，上面的实现在 `TO` 为 `void` 类型时甚至无法成功实例化，因为形参类型不能是 `void` 类型（而 `aux()` 恰恰是用这样的形参声明的）。对于所有这些情况，我们都需要额外的偏特化。然而，为 `const` 与 `volatile` 限定符的每一种可能组合都添加这样的特化，很快就会变得笨重而难以驾驭。我们可以改为给辅助类模板增加一个额外的模板形参，如下所示：

```cpp
template<typename FROM, typename TO, bool = IsVoidT<TO>::value
                                            || IsArrayT<TO>::value
                                            || IsFunctionT<TO>::value>
struct IsConvertibleHelper {
  using Type = std::integral_constant<bool,
                                      IsVoidT<TO>::value
                                      && IsVoidT<FROM>::value>;
};

template<typename FROM, typename TO>
struct IsConvertibleHelper<FROM,TO,false> {
  ...  // 此处为 IsConvertibleHelper 先前的实现
};
```

额外的布尔模板形参确保所有这些特殊情况都使用主辅助萃取模板的实现。如果我们转换的目标是数组或函数（此时 `IsVoidT<TO>` 为假），或者 `FROM` 为 `void` 而 `TO` 不是 `void`，它就给出 `false_type`；但对于两个 `void` 类型，它会给出 `false_type`。所有其他情况都为第三个形参产生 `false` 实参，因而会选中那份偏特化，它对应的正是我们已经讨论过的实现。

!!! note "注 19.5　末句的 `false_type`"
    上面这段按原书原样译出：句末称两个 `void` 类型会得到 `false_type`，但按主模板的定义 `IsVoidT<TO>::value && IsVoidT<FROM>::value`，此时得到的应是 `true_type`；否则第 3 条“转换为 `void` 应当给出 `true`”就无从实现。译文未改动原书措辞，读者按代码理解即可。

参见 19.8.2 节（原书第 453 页）关于如何实现 `IsArrayT` 的讨论，以及 19.8.3 节（原书第 454 页）关于如何实现 `IsFunctionT` 的讨论。

C++ 标准库提供了对应的类型萃取 `std::is_convertible<>`，见 D.3.3 节（原书第 727 页）。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../194-基于-sfinae-的萃取/"><span>上一页 <span aria-hidden="true">←</span></span><strong>19.4 基于 SFINAE 的萃取</strong></a>
<a class="section-pager__link section-pager__next" href="../196-检测成员/"><span>下一页 <span aria-hidden="true">→</span></span><strong>19.6 检测成员</strong></a>
</nav>
