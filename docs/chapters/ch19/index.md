---
title: "第 19 章 实现 traits"
---

# 第 19 章　实现 traits {#第19章-实现-traits}

<div class="chap-en">Chapter 19 · Implementing Traits</div>

<div class="chap-meta"><span>约 2.7 万字</span><span>阅读约 63 分钟</span><span>无图表</span></div>

> 原书章节：[第 19 章](index.md) Implementing Traits（原书第 2 版，2017）  
> 术语约定：专业术语首次出现时以「中文（English）」标注，其后按附录术语表统一；C++ 关键字、标识符、标准库组件名保留原文。

!!! abstract "本章导读"
    本章是全书最长的一章，系统讲解 traits 技术的实现与组合：

    1. **累积序列**：19.1 从一个 accumulate 例子引出固定 traits、值 traits 与参数化 traits。
    2. **traits 与 policy**：19.2 辨析二者的区别，并讨论成员模板与模板模板形参、多策略组合与通用迭代器。
    3. **类型函数**：19.3 介绍元素类型、变换 traits、谓词 traits 与结果类型 traits。
    4. **SFINAE traits**：19.4 讨论用 SFINAE 排除重载/偏特化、泛型 lambda 与对 SFINAE 友好的 traits。
    5. **IsConvertibleT**：19.5 完整实现一个可转换性 traits。
    6. **检测成员**：19.6 介绍检测成员类型、任意成员类型、非类型成员与用泛型 lambda 检测。
    7. **其他技术**：19.7 讨论 if-then-else、检测不抛出的操作与 traits 便利工具。
    8. **类型分类**：19.8 讨论基本类型、复合类型、函数类型、类类型与枚举类型的判定。
    9. **policy traits**：19.9 以只读形参类型为例说明 policy traits。

模板使我们能够针对各种类型对类和函数进行参数化。人们很容易想要引入尽可能多的模板形参，以便对某个类型或算法的每一个方面都加以定制。这样一来，我们那些“模板化”的组件就能被实例化，以满足客户代码的确切需求。然而，从实践的角度看，为了达到最大程度的参数化而引入几十个模板形参，几乎从来都不是人们所希望的。客户代码中必须把相应的实参全部逐一写出，实在过于繁琐；而且每增加一个模板形参，组件与客户之间的契约就复杂一分。

幸运的是，事实表明，我们本想引入的大多数额外形参都有合理的默认值。在某些情形下，额外形参完全由少数几个主要形参决定，而我们将会看到，这类额外形参可以干脆省略。另一些形参则可以给出依赖于主要形参的默认值，这些默认值能满足大多数场合的需要，但偶尔（为某些特殊应用）必须被改写。还有一些形参与主要形参无关：在某种意义上，它们本身就是主要形参，只不过存在几乎总能满足要求的默认值。

**萃取**（trait，或称萃取模板）是一类 C++ 编程装置（device），它极大地便利了对工业级模板设计中出现的这类额外形参的管理。本章将展示若干情形，说明萃取在其中的用处，并演示各种技术，使你能够编写出稳健而强大的、自己的此类装置。

这里介绍的大多数萃取都以某种形式存在于 C++ 标准库中。不过，为了清晰起见，我们常常给出简化实现，省略工业级实现（例如标准库中的那些）所包含的某些细节。出于这一原因，我们也使用了自己的命名方案，不过它很容易对应到标准库的萃取上。

<div class="chapter-map-note">本章篇幅较长，正文已按小节分页，当前页只加载本章开头内容。可按原书顺序阅读，也可直接跳到需要的小节。</div>
<nav class="chapter-parts" aria-label="本章分节阅读">
<div class="chapter-part-pair">
<a class="chapter-part-main" href="191-一个示例累加一个序列/"><span class="part-no">19.1</span><span class="part-title">一个示例：累加一个序列</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="192-萃取与策略及策略类之比较/"><span class="part-no">19.2</span><span class="part-title">萃取与策略及策略类之比较</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="193-类型函数/"><span class="part-no">19.3</span><span class="part-title">类型函数</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="194-基于-sfinae-的萃取/"><span class="part-no">19.4</span><span class="part-title">基于 SFINAE 的萃取</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="195-isconvertiblet/"><span class="part-no">19.5</span><span class="part-title">IsConvertibleT</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="196-检测成员/"><span class="part-no">19.6</span><span class="part-title">检测成员</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="197-其他萃取技术/"><span class="part-no">19.7</span><span class="part-title">其他萃取技术</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="198-类型分类/"><span class="part-no">19.8</span><span class="part-title">类型分类</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="199-策略萃取/"><span class="part-no">19.9</span><span class="part-title">策略萃取</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="1910-标准库中的类型萃取/"><span class="part-no">19.10</span><span class="part-title">标准库中的类型萃取</span><span class="part-kind">正文</span></a>
</div>
<div class="chapter-part-pair">
<a class="chapter-part-main" href="1911-后记/"><span class="part-no">19.11</span><span class="part-title">后记</span><span class="part-kind">正文</span></a>
</div>
</nav>



<script type="application/json" id="book-chapter-anchor-map">{"191-一个示例累加一个序列":{"page":"191-一个示例累加一个序列/","anchor":"191-一个示例累加一个序列"},"1911-固定萃取":{"page":"191-一个示例累加一个序列/","anchor":"1911-固定萃取"},"1912-值萃取":{"page":"191-一个示例累加一个序列/","anchor":"1912-值萃取"},"1913-参数化萃取":{"page":"191-一个示例累加一个序列/","anchor":"1913-参数化萃取"},"192-萃取与策略及策略类之比较":{"page":"192-萃取与策略及策略类之比较/","anchor":"192-萃取与策略及策略类之比较"},"1921-萃取与策略区别何在":{"page":"192-萃取与策略及策略类之比较/","anchor":"1921-萃取与策略区别何在"},"1922-成员模板与模板模板形参":{"page":"192-萃取与策略及策略类之比较/","anchor":"1922-成员模板与模板模板形参"},"1923-组合多个策略和或萃取":{"page":"192-萃取与策略及策略类之比较/","anchor":"1923-组合多个策略和或萃取"},"1924-用通用迭代器进行累积":{"page":"192-萃取与策略及策略类之比较/","anchor":"1924-用通用迭代器进行累积"},"193-类型函数":{"page":"193-类型函数/","anchor":"193-类型函数"},"1931-元素类型":{"page":"193-类型函数/","anchor":"1931-元素类型"},"1932-变换萃取":{"page":"193-类型函数/","anchor":"1932-变换萃取"},"移除引用":{"page":"193-类型函数/","anchor":"移除引用"},"添加引用":{"page":"193-类型函数/","anchor":"添加引用"},"移除限定符":{"page":"193-类型函数/","anchor":"移除限定符"},"退化":{"page":"193-类型函数/","anchor":"退化"},"1933-谓词萃取":{"page":"193-类型函数/","anchor":"1933-谓词萃取"},"issamet":{"page":"193-类型函数/","anchor":"issamet"},"true_type-与-false_type":{"page":"193-类型函数/","anchor":"true_type-与-false_type"},"1934-结果类型萃取":{"page":"193-类型函数/","anchor":"1934-结果类型萃取"},"declval":{"page":"193-类型函数/","anchor":"declval"},"194-基于-sfinae-的萃取":{"page":"194-基于-sfinae-的萃取/","anchor":"194-基于-sfinae-的萃取"},"1941-用-sfinae-剔除函数重载":{"page":"194-基于-sfinae-的萃取/","anchor":"1941-用-sfinae-剔除函数重载"},"基于-sfinae-的萃取的替代实现策略":{"page":"194-基于-sfinae-的萃取/","anchor":"基于-sfinae-的萃取的替代实现策略"},"把基于-sfinae-的萃取做成谓词萃取":{"page":"194-基于-sfinae-的萃取/","anchor":"把基于-sfinae-的萃取做成谓词萃取"},"1942-用-sfinae-剔除偏特化":{"page":"194-基于-sfinae-的萃取/","anchor":"1942-用-sfinae-剔除偏特化"},"1943-用泛型-lambda-实现-sfinae":{"page":"194-基于-sfinae-的萃取/","anchor":"1943-用泛型-lambda-实现-sfinae"},"1944-对-sfinae-友好的萃取":{"page":"194-基于-sfinae-的萃取/","anchor":"1944-对-sfinae-友好的萃取"},"195-isconvertiblet":{"page":"195-isconvertiblet/","anchor":"195-isconvertiblet"},"处理特殊情况":{"page":"195-isconvertiblet/","anchor":"处理特殊情况"},"196-检测成员":{"page":"196-检测成员/","anchor":"196-检测成员"},"1961-检测成员类型":{"page":"196-检测成员/","anchor":"1961-检测成员类型"},"处理引用类型":{"page":"196-检测成员/","anchor":"处理引用类型"},"注入类名":{"page":"196-检测成员/","anchor":"注入类名"},"1962-检测任意成员类型":{"page":"196-检测成员/","anchor":"1962-检测任意成员类型"},"1963-检测非类型成员":{"page":"196-检测成员/","anchor":"1963-检测非类型成员"},"检测成员函数":{"page":"196-检测成员/","anchor":"检测成员函数"},"检测其他表达式":{"page":"196-检测成员/","anchor":"检测其他表达式"},"1964-用泛型-lambda-检测成员":{"page":"196-检测成员/","anchor":"1964-用泛型-lambda-检测成员"},"197-其他萃取技术":{"page":"197-其他萃取技术/","anchor":"197-其他萃取技术"},"1971-若-则-否则":{"page":"197-其他萃取技术/","anchor":"1971-若-则-否则"},"1972-检测不抛出的操作":{"page":"197-其他萃取技术/","anchor":"1972-检测不抛出的操作"},"1973-萃取的便利化":{"page":"197-其他萃取技术/","anchor":"1973-萃取的便利化"},"别名模板与萃取":{"page":"197-其他萃取技术/","anchor":"别名模板与萃取"},"变量模板与萃取":{"page":"197-其他萃取技术/","anchor":"变量模板与萃取"},"198-类型分类":{"page":"198-类型分类/","anchor":"198-类型分类"},"1981-判定基本类型":{"page":"198-类型分类/","anchor":"1981-判定基本类型"},"1982-判定复合类型":{"page":"198-类型分类/","anchor":"1982-判定复合类型"},"指针":{"page":"198-类型分类/","anchor":"指针"},"引用":{"page":"198-类型分类/","anchor":"引用"},"数组":{"page":"198-类型分类/","anchor":"数组"},"成员指针":{"page":"198-类型分类/","anchor":"成员指针"},"1983-识别函数类型":{"page":"198-类型分类/","anchor":"1983-识别函数类型"},"1984-判定类类型":{"page":"198-类型分类/","anchor":"1984-判定类类型"},"1985-判定枚举类型":{"page":"198-类型分类/","anchor":"1985-判定枚举类型"},"199-策略萃取":{"page":"199-策略萃取/","anchor":"199-策略萃取"},"1991-只读形参类型":{"page":"199-策略萃取/","anchor":"1991-只读形参类型"},"1910-标准库中的类型萃取":{"page":"1910-标准库中的类型萃取/","anchor":"1910-标准库中的类型萃取"},"1911-后记":{"page":"1911-后记/","anchor":"1911-后记"}}</script>
