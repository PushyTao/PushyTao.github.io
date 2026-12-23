---
title: C++ 实现接口与实现分离后，文件变得更多了，到底有什么好处？
date: 2025-09-27 14:34:00
author: Lion 莱恩呀
source: https://www.zhihu.com/question/471434830/answer/1955279064282666249
description: 给 Person 加一个私有成员，为什么连 main.cpp 都要重新编译？从这个例子看 Pimpl 如何隔离头文件依赖、隐藏实现、维持二进制兼容，以及什么时候值得用它。
categories:
  - 技术笔记
tags:
  - C++
  - 代码设计
---

> 根据 **Lion 莱恩呀** 于 2025 年 9 月 27 日 14:34 发布的[知乎回答](https://www.zhihu.com/question/471434830/answer/1955279064282666249)整理。原文两张技术图改用表格说明，文末附本站补充的代码示例。

一个简单的 `Person` 类，为什么有的教程要拆成四个文件？可以先想象一次很小的改动。给 `Person` 增加一个私有成员，所有调用它的代码都原封不动。**下一次构建，有多少文件要跟着重新编译？**

<!-- more -->

## 为什么写了 private，调用方还要重新编译？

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

## 调用一次成员函数，背后发生了什么？

原图用 `Widget` 展示了一个对象从创建到销毁的过程。

| 阶段 | 调用方 | Widget 内部 |
| --- | --- | --- |
| 创建 | 定义局部变量 `Widget w;` | 构造函数创建 `WidgetImpl`，交给 `std::unique_ptr` 管理 |
| 调用 | 执行 `w.doSomething()` | 通过指针调用实现对象的 `actualLogic()`，再把结果返回给调用方 |
| 销毁 | `w` 离开作用域 | `Widget` 析构时，智能指针负责销毁实现对象 |

调用方只需知道有哪些操作。维护库的人可以把缓存、辅助函数和第三方库的细节留在实现文件里。阅读公共头文件时，也就不用从一长串内部声明里找出自己能用的接口。

## 为什么发布二进制库时尤其有用？

假设应用程序已经用旧版头文件编译好了，其中有一个 `Person people[2];`。程序按编译时的 `sizeof(Person)` 计算第二个元素的地址。如果新版动态库直接给 `Person` 增加成员，导致对象大小变化，旧程序和新库就可能对第二个元素的位置产生分歧。即使所有公开函数的名字和参数都没变，程序也可能出错。

采用 Pimpl 后，新增的字段放进单独分配的 `Impl`。在相同的编译环境下，外层 `Person` 的成员仍是原来的智能指针，数组元素的间距可以保持不变。

这有助于维持 **ABI（应用程序二进制接口）兼容性**。要让旧程序安全地换用新库，还得保证导出符号、调用约定、虚函数表等兼容。Pimpl 解决的是其中与私有实现布局有关的部分。

## 一个 Person 值得拆成四个文件吗？

原回答建议初学者先用普通的 `.h` 和 `.cpp`。多引入一个实现类，要多写转发代码，调试时也要多跳一层。上面 `Widget` 的写法还会为每个对象单独分配内存，访问数据时多一次间接寻址。

判断是否值得，可以看两件事。

- **改一次内部实现，会让多少模块重编译？** 如果公共头文件被广泛引用，私有依赖又经常变化，优先考虑在这里使用 Pimpl。
- **能否要求所有调用方一起重新编译？** 即使库很小，只要需要让第三方继续使用旧程序，又想独立更新动态库，就值得认真考虑 Pimpl。

如果只是练习写类，或者整个项目几秒钟就能重新构建，也没有对外发布二进制库的计划，保留简单的两文件写法就很好。

## 补充示例：两个文件也能实现 Pimpl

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
