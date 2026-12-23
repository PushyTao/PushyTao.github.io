---
title: C++ 实现接口与实现分离后，文件变得更多了，到底有什么好处？
date: 2025-09-27 14:34:00
updated: 2026-12-23 14:04:41
author: Lion 莱恩呀
source: https://www.zhihu.com/question/471434830/answer/1955279064282666249
description: 给 Person 加一个私有成员，为什么连 main.cpp 都要重新编译？从这个例子看 Pimpl 如何隔离头文件依赖、隐藏实现、维持二进制兼容，以及什么时候值得用它。
categories:
  - 技术笔记
tags:
  - C++
  - 代码设计
---

> 原文作者 **Lion 莱恩呀**，2025 年 9 月 27 日 14:34 发布于[知乎](https://www.zhihu.com/question/471434830/answer/1955279064282666249)。

<!-- more -->

## 原文

这是 C++ 最常用的一种设计模式：<strong>类的接口和实现分离</strong>。最典型的实现就是<strong>Pimpl (Pointer to Implementation) </strong>惯用法。

先说结论：除了大型项目和要发布给第三方使用的二进制库必须严格 实现<strong>类的接口和实现分离 </strong>外<strong>，</strong>小型项目或个人练习的Demo没有太大的必要去使用Pimpl惯用法。

题主在书上或网络上看到的 Person 类用四个源文件 教程的可能原因是：

1. 写教程的人参与大量的大型项目，养成了类的接口和实现分离的习惯。
2. 写教程的人想帮读者养成良好的 Pimpl 习惯。

<strong>Pimpl</strong>惯用法的工作流程：

![Pimpl 工作流程，Widget 创建、调用和销毁 WidgetImpl 的时序图](/images/cpp-pimpl/widget-lifecycle.webp)

### 接口和实现分离带来的好处

#### 1、降低编译依赖

<strong>编译防火墙，降低编译依赖</strong>是大型项目大量应用 Pimpl 模式的主要原因。

普通的 C++ 类设计，类的私有成员和依赖的头文件都必须放在类的头文件（`.h`）。

1. 如果一个类用第三方库的类型作为私有成员，那么该库的头文件必须包含在类的头文件中。
2. 如果类的私有成员变量的类型、名称或数量发生了任何微小的变化。

<strong>结果：</strong> 任何包含这个头文件的源文件（`.cpp`）都要重新编译。拥有数千个源文件的大型项目一个核心头文件的改动就要数千个文件进行<strong>级联重新编译</strong>。

Pimpl 模式引入一个“实现”类（`Impl`）和前置声明，在编译系统之间建立一道 <strong>“防火墙”</strong> ：

- <strong>隔离实现细节：</strong> 所有的私有成员、私有函数和相关的头文件 `#include` 都移动到 `Impl` 类定义所在的 `.cpp` 文件。
- <strong>前置声明：</strong> 主类的头文件只要对 `Impl` 类进行<strong>前置声明</strong>（`class PersonImpl;`），不用知道内部结构。

<strong>效果：</strong> 修改 `Impl` 类的私有成员，主类的头文件（`Person.h`）内容保持不变。所有包含 `Person.h` 的源文件都不会重新编译。只有 `Person.cpp` 文件（ `PersonImpl` 的完整定义）要重新编译。非常好的减少编译依赖。

![Pimpl 方式与普通方式下 Person.h、Person.cpp、main.cpp 和第三方头文件的编译依赖对比](/images/cpp-pimpl/compilation-dependencies.webp)

#### 2、真正的封装和信息隐藏

C++ 的 `private` 关键字是可以阻止外部代码直接访问私有成员，但这些私有成员的声明还是会暴露在头文件。谁都能看到类的内部实现细节，不符合<strong>信息隐藏</strong>的原则。

Pimpl 模式把所有实现细节（包括内部数据结构、辅助函数、内部使用的第三方库头文件）完全隐藏在 `.cpp` 文件。查看主类的头文件只能看到<strong>公有接口</strong>和那个指向实现的指针。实现<strong>真正的接口与实现分离</strong>，类对外部来说就是一个“黑盒”，只暴露功能，不暴露工作方式。

#### 3、二进制兼容性

发布给第三方使用的 C++ 库，[ABI 兼容性](https://zhida.zhihu.com/search?content_id=749222654&content_type=Answer&match_order=1&q=ABI+%E5%85%BC%E5%AE%B9%E6%80%A7&zhida_source=entity)是非常大的问题。

一个类的大小和成员的内存布局是编译器确定的。如果一个已发布的库，在后续版本修改类的私有成员，那么：

1. 类的大小发生了变化。
2. 所有依赖于旧版本库编译的程序，链接新版本库就会因为内存布局不匹配导致<strong>运行时崩溃</strong>。

用 Pimpl 模式后，主类的大小是<strong>固定且最小化</strong>的，因为只包含一个指针的大小。

- 只要主类的<strong>公有接口</strong>（函数签名）没有变化，不管 `Impl` 类怎么修改、添加或删除私有成员，主类本身的内存布局和大小都不会改变。
- 库在更新内部实现时，<strong>可以保持二进制兼容性</strong>。不用重新编译应用程序的代码，只要替换新的库文件就可以。

### 适用性

要不要用<strong>接口与实现分离</strong>得看：愿不愿意牺牲代码的简洁，来换取工程上的高效率和稳定。

（1）大型工程项目虽然不强制<strong>接口与实现彻底分离</strong>。<strong>但也几乎是必需品。</strong>

（2）对于库的 API 设计。<strong>必须使用，特别是在发布二进制库。</strong>

（3）小型项目、个人练习就<strong>不推荐，没有必要过度设计。</strong> 小型项目的编译时间不是问题，Pimpl 带来的编译优化收益微乎其微，甚至可以忽略不计。只会带来<strong>代码冗余</strong>、<strong>文件数量增加</strong>和<strong>调试时的逻辑跳转</strong>的负面影响，远远大于带来的好处。

<strong>例外：</strong> 小型项目如果核心目标是作为一个独立的、要保持 ABI 兼容性的库发布，也可以用 Pimpl。

<strong>建议：</strong>

- <strong>初期：</strong> 重点是掌握 C++ 的基础语法、内存管理和面向对象设计，用普通两文件模式就好。<strong>不要为了用 Pimpl 而用 Pimpl</strong>。
- <strong>进阶：</strong> 参与大型项目，或设计一个要发布给外部用户的库，就要认真学习 Pimpl 惯用法。

Pimpl 惯用法是 <strong>“按需使用”</strong> 。只有要解决<strong>编译时间</strong>和<strong>ABI兼容性</strong>，它的价值才能真正体现出来。

| 特性 | 接口与实现分离（Pimpl） | 传统两文件（.h/.cpp） |
| --- | --- | --- |
| 文件数量 | 很多 | 较少（2个） |
| 编译速度 | 大型项目较快 | 较慢 |
| 信息隐藏 | 很好 | 一般（ |
| ABI 兼容性 | 优秀 | 差 |
| 代码复杂度 | 较高 | 较低 |
| 适用场景 | 大型项目、库开发 | 小型项目、新手练习、内部模块 |

## AI总结

一个简单的 `Person` 类，为什么有的教程要拆成四个文件？可以先想象一次很小的改动。给 `Person` 增加一个私有成员，所有调用它的代码都原封不动。**下一次构建，有多少文件要跟着重新编译？**

### 为什么写了 private，调用方还要重新编译？

把成员函数的定义放进 `Person.cpp` 后，修改函数体通常只需要重新编译这个源文件。但只要私有成员还写在 `Person.h` 里，修改它们就会改动公共头文件。

例如，`main.cpp` 里写了 `Person p;`。编译器得知道为 `p` 留多少空间。即使 `main.cpp` 没有权限访问某个成员，编译器也得把它算进对象布局。如果这个成员按值存放第三方库的对象，编译器还得看到那个类型的完整定义。

`private` 限制了谁能访问成员。要让调用方连成员的类型都不必知道，可以用 **Pimpl（Pointer to Implementation，指向实现的指针）**。在头文件里前置声明 `Impl`，让 `Person` 持有指向它的智能指针，再把 `Impl` 的定义和它需要的头文件移到 `Person.cpp`。

| 改动 | 私有成员写在 Person.h | 私有成员写在 Person.cpp 的 Impl 中 |
| --- | --- | --- |
| 只改 .cpp 中的函数体 | 重新编译 Person.cpp | 重新编译 Person.cpp |
| 增加一个私有数据成员 | 改动 Person.h，依赖它的源文件通常都要重编译 | 只改 Person.cpp，调用方可复用原有目标文件 |
| 替换内部使用的第三方类型 | 第三方头文件可能随 Person.h 传给调用方 | 第三方依赖留在 Person.cpp |
| 修改公开函数的签名 | 需要更新公共头文件 | 同样需要更新公共头文件 |

这就是原回答所说的“编译防火墙”。如果只有一个文件包含 `Person.h`，差别很小。如果它又被许多公共头文件包含，一次内部改动就可能让互不相干的模块一起重编译。Pimpl 能缩小这次改动的影响范围。生成最终程序时，仍可能需要重新链接。

### 调用一次成员函数，背后发生了什么？

原图用 `Widget` 展示了一个对象从创建到销毁的过程。

| 阶段 | 调用方 | Widget 内部 |
| --- | --- | --- |
| 创建 | 定义局部变量 `Widget w;` | 构造函数创建 `WidgetImpl`，交给 `std::unique_ptr` 管理 |
| 调用 | 执行 `w.doSomething()` | 通过指针调用实现对象的 `actualLogic()`，再把结果返回给调用方 |
| 销毁 | `w` 离开作用域 | `Widget` 析构时，智能指针负责销毁实现对象 |

调用方只需知道有哪些操作。维护库的人可以把缓存、辅助函数和第三方库的细节留在实现文件里。阅读公共头文件时，也就不用从一长串内部声明里找出自己能用的接口。

### 为什么发布二进制库时尤其有用？

假设应用程序已经用旧版头文件编译好了，其中有一个 `Person people[2];`。程序按编译时的 `sizeof(Person)` 计算第二个元素的地址。如果新版动态库直接给 `Person` 增加成员，导致对象大小变化，旧程序和新库就可能对第二个元素的位置产生分歧。即使所有公开函数的名字和参数都没变，程序也可能出错。

采用 Pimpl 后，新增的字段放进单独分配的 `Impl`。在相同的编译环境下，外层 `Person` 的成员仍是原来的智能指针，数组元素的间距可以保持不变。

这有助于维持 **ABI（应用程序二进制接口）兼容性**。要让旧程序安全地换用新库，还得保证导出符号、调用约定、虚函数表等兼容。Pimpl 解决的是其中与私有实现布局有关的部分。

### 一个 Person 值得拆成四个文件吗？

原回答建议初学者先用普通的 `.h` 和 `.cpp`。多引入一个实现类，要多写转发代码，调试时也要多跳一层。上面 `Widget` 的写法还会为每个对象单独分配内存，访问数据时多一次间接寻址。

判断是否值得，可以看两件事。

- **改一次内部实现，会让多少模块重编译？** 如果公共头文件被广泛引用，私有依赖又经常变化，优先考虑在这里使用 Pimpl。
- **能否要求所有调用方一起重新编译？** 即使库很小，只要需要让第三方继续使用旧程序，又想独立更新动态库，就值得认真考虑 Pimpl。

如果只是练习写类，或者整个项目几秒钟就能重新构建，也没有对外发布二进制库的计划，保留简单的两文件写法就很好。

### 补充示例：两个文件也能实现 Pimpl

下面用 C++14 写一个最小的 `Person`。只有 `Person.cpp` 需要知道 `Impl` 的完整定义，所以可以把它直接写在那里，省去单独的 `PersonImpl.h` 和 `PersonImpl.cpp`。

```cpp
// Person.h
#pragma once
#include <memory>

class Person {
public:
    explicit Person(int age);
    ~Person();
    int age() const;

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

```cpp
// Person.cpp
#include "Person.h"

struct Person::Impl {
    explicit Impl(int value) : age(value) {}
    int age;
};

Person::Person(int age) : impl_(std::make_unique<Impl>(age)) {}
Person::~Person() = default;

int Person::age() const {
    return impl_->age;
}
```

这里刻意把 `~Person()` 的定义放在 `Impl` 定义之后。`std::unique_ptr` 可以指向尚未完整定义的类型，但默认删除器销毁对象时需要看到完整类型。这个最小版本没有提供复制和移动操作。

可以试着在 `Impl` 里加一个 `int cachedAge = 0;`。重新编译 `Person.cpp` 后，把它与原来的 `main.o` 重新链接。只要 `main.cpp` 仅通过 `Person.h` 使用这个类，它就不需要知道新字段的存在。**两个文件已经足够把这次改动留在实现内部。**

关于不完整类型和特殊成员函数的处理，可参阅 [cppreference 的 PImpl 说明](https://en.cppreference.com/w/cpp/language/pimpl.html)。关于稳定库 ABI 的设计建议，可参阅 [C++ Core Guidelines I.27](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Ri-pimpl)。
