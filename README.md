# C++ 模板：完整指南

**C++ Templates: The Complete Guide**

中文译注 · David Vandevoorde、Nicolai M. Josuttis、Douglas Gregor · Addison-Wesley · 第 2 版（2017）

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · [完整目录](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/contents/) · [术语表](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/Cpp_Templates-Chinese-Version)

> 从函数模板到元编程与表达式模板，理解模板机制与泛型库设计。

## 导读

《C++ Templates》第 2 版是模板领域的权威著作。它先从函数模板、类模板、非类型参数、可变参数模板讲起，再深入名称查找、实例化、模板实参推导、特化与重载，最后进入 traits、类型列表、元组、判别联合、表达式模板等设计技术。

这本书同时讲「语言规则」和「库设计」：既解释编译器为什么这样推导，也展示如何把这些规则组织成可复用的泛型组件。附录 A–E 覆盖单一定义规则、值类别、重载解析、标准类型工具与概念，适合随时回查。

**适合读者**：想深入理解模板机制、编写泛型库或框架的 C++ 程序员；需要处理模板报错与编译期设计的人。

**阅读建议**

- 第 1–11 章打基础，第 12–17 章深入名称、实例化与推导。
- 第 18–28 章进入模板设计：traits、类型列表、元组、表达式模板。
- 附录 A–E 当参考手册用，遇到 ODR、值类别、重载解析问题时再翻。

## 内容概览

正文 28 章 + 附录 A–E 全译。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第 1 卷 | 基础 | 第 1–11 章 | 11 |
| 第 2 卷 | 深入模板 | 第 12–17 章 | 6 |
| 第 3 卷 | 模板与设计 | 第 18–28 章 | 11 |
| 附录 | 参考资料 | 附录 A–E | 5 |

<details>
<summary>展开完整章目（33 篇）</summary>

**第1卷　基础**

- 第 1 章　函数模板
- 第 2 章　类模板
- 第 3 章　非类型模板参数
- 第 4 章　可变参数模板
- 第 5 章　棘手的细节
- 第 6 章　移动语义与 enable_if<>
- 第 7 章　按值传递还是按引用传递？
- 第 8 章　编译期编程
- 第 9 章　实践中的模板
- 第 10 章　模板基本术语
- 第 11 章　泛型库

**第2卷　深入模板**

- 第 12 章　深入基础
- 第 13 章　模板中的名称
- 第 14 章　实例化
- 第 15 章　模板实参推导
- 第 16 章　特化与重载
- 第 17 章　未来方向

**第3卷　模板与设计**

- 第 18 章　模板的多态威力
- 第 19 章　实现 traits
- 第 20 章　基于类型属性的重载
- 第 21 章　模板与继承
- 第 22 章　桥接静态多态与动态多态
- 第 23 章　元编程
- 第 24 章　类型列表
- 第 25 章　元组
- 第 26 章　判别联合
- 第 27 章　表达式模板
- 第 28 章　调试模板

**附录　参考资料**

- 附录 A　单一定义规则
- 附录 B　值类别
- 附录 C　重载解析
- 附录 D　标准类型工具
- 附录 E　概念

</details>

## 译本特色

- 28 章正文 + 附录 A–E，覆盖从语法细节到库设计。
- 194 节、9 张表、10 幅插图，编号沿用原书。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/glossary/)收录 598 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | [操作系统：三个简单部分](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · [Linux/UNIX 系统编程接口](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · **C++ 模板：完整指南** · [C++ 并发编程实战](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · [破解编程面试：189 道编程题与解答](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 David Vandevoorde、Nicolai M. Josuttis、Douglas Gregor 与 Addison-Wesley 所有，请勿用于商业用途。
