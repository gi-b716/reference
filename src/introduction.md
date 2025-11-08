# 序言

> 文件：[introduction.md](https://github.com/gi-b716/reference/blob/master/src/introduction.md)\
> 提交哈希：`e122eefff3fef362eb7e0c08fb7ffbf5f9461905`\
> 译文更新日期：2025/11/8

本参考手册是 Rust 编程语言的主要参考手册。

> [!NOTE]
> 有关本参考手册中已知的错误和遗漏，请参阅我们的 [GitHub issues]。如果您发现编译器行为与此处的文本不一致的情况，请提出 issue 以便我们更正。

## Rust 发行版

Rust 每六周发布一次新版本。
该语言的第一个稳定版本是 Rust 1.0.0，其次是 Rust 1.1.0，依此类推。
工具（`rustc`、`cargo` 等）和文档（[标准库]、本参考手册等）随语言发布一起发布。

本参考手册的最新版本与最新的 Rust 版本相匹配，总是可以在 <https://doc.rust-lang.org/reference/> 找到。
可以通过在链接的“reference”段之前添加 Rust 版本来找到以前的版本。
例如，Rust 1.49.0 的参考位于 <https://doc.rust-lang.org/1.49.0/reference/>。

> [!NOTE]
> 编者注：在翻译中保留了原文链接，本翻译项目有且仅有当前链接下的一个版本。

## 本参考手册不是什幺

本参考手册不作为该语言的介绍。
本参考手册假设您熟悉该语言。
有一本单独的[书]可以帮助您熟悉 Rust 编程语言。

本参考手册也不作为 Rust 语言发行版中包含的[标准库]的参考资料。
Rust 的库文档是从其源代码文件中提取的文档属性。
很多人们认为的语言特性（features）实际上都是标准库提供的，因此您正在寻找的特性可能在那里，而不是在这里。

同样的，本参考手册通常不会记录 `rustc` 与 Cargo 的细节。
`rustc` 有自己的 [rustc book]。
Cargo 有一本 [cargo book]，其中包含 [cargo reference]。
有一些页面（例如[链接]）仍然描述了 `rustc` 的工作原理。

本参考手册仅作为稳定版 Rust 中可用内容的参考。
对于正在开发的不稳定特性，请参阅 [Unstable Book]。

Rust 编译器（包括 `rustc`）将执行编译优化。
该参考手册不指定编译器如何优化。
相反，我们将编译后的程序视为一个黑盒子。
您只能通过运行它、向其提供输入并观察其输出来推断它的优化方式。
所有编译器的优化效果与程序的运行结果都必须符合该参考手册的内容。

## 如何使用这本参考手册

本参考手册并不假设您正在按顺序阅读。
每一章通常可以独立阅读，但会交叉链接到其他章节以了解它们所相关的内容，但不进行讨论。

阅读本参考手册主要有两种方式。

第一是回答一个具体问题。
如果您知道哪一章回答了该问题，则可以跳到目录中的该章。
否则，您可以按 `s` 键或单击顶部栏上的放大镜来搜索与您的问题相关的关键字。
例如，假设您想知道在 let 语句中创建的临时值何时被销毁。
如果您还不知道在[表达式]中定义了[临时对象的生命周期]，您可以搜索“temporary let”，第一个搜索结果将带您到该部分。

第二是全面提高您对语言某个方面的了解。
在这种情况下，只需浏览目录，直到看到您想了解更多的内容，然后开始阅读。
如果某个链接看起来很有趣，请单击它，然后阅读该部分的内容。

也就是说，阅读这本参考手册没有错误的方式。阅读您认为对您最有帮助的内容。

### 约定

与所有技术书籍一样，本书在显示信息的方式上有一些约定。
这些约定如下。

* 定义术语的语句中，*术语*以斜体表示。
  每当术语在其定义章节之外使用时，通常会有一个指向该术语定义部分的链接。

  这是一个定义*示例术语*的示例。

* 正文描述了最新的稳定版本，与以前版本的差异按版本块分开：

  > [!EDITION-2018]
  > 在 2018 年版本之前，行为是这样的。2018 年版本后，行为变成了那样。

* 关于本手册状态的有用信息，或指出有用但大多超出本手册范围的信息，都注释于注释块中。

  > [!NOTE]
  > 这是一个示例注释。

* 示例块包含了演示某些规则或指出某些有趣方面的示例。某些示例可能包含隐藏的行，可以通过单击悬停或点击示例时出现的眼睛图标来查看。

  > [!EXAMPLE]
  > 这是一个代码块示例。
  > ```rust
  > println!("hello world");
  > ```

* 显示语言中不健全行为或可能令人困惑的语言特性的警告会显示在特殊的警告框中。

  > [!WARNING]
  > 这是一个示例警告。

* 文本中的内联代码片段位于 `<code>` 标签内。

  较长的代码示例位于语法高亮框中，该框的右上角有用于复制、执行和显示隐藏行的控件。

  ```rust
  # // 这是一个隐藏行
  fn main() {
      println!("This is a code example");
  }
  ```

  除非另有说明，所有示例都是为最新版本编写的。

* 语法和词法产生式在[表义符]章节中描述。

r[example.rule.label]
* 规则标识符出现在用方括号括起来的每个语言规则之前。这些标识符提供了一种引用和链接到语言中特定规则的方法（[示例]）。规则标识符使用句点将部分从最通用到最具体进行分隔（例如 [destructors.scope.nesting.function-body]）。在窄屏幕上，规则名称将折叠显示为 `[*]`。

  可以单击规则名称以链接到该规则。

  > [!WARNING]
  > 规则的组织目前正在变化中。暂时，这些标识符名称在发行版之间不稳定，如果更改这些规则，指向这些规则的链接可能会失败。我们打算在组织确定后固定这些标识符，以便指向规则名称的链接不会在发行版之间中断。

* 具有关联测试的规则将在其下方包含一个 `Tests` 链接（在窄屏幕上，链接为 `[T]`）。单击该链接将弹出一个测试列表，可以单击这些测试以查看测试。例如，请参阅 [input.encoding.utf8]。

  将规则链接到测试是一项正在进行的工作。有关概述，请参阅[测试概要](test-summary.md)章节。

## 贡献

我们欢迎各种形式的贡献。

您可以通过在 [the Rust Reference repository] 开启 issue 或发送 pull request 来为本参考手册做出贡献。
如果本参考手册没有回答您的问题，并且您认为答案在其范围内，请不要犹豫，[提出 issue]或在 [Zulip] 的 `t-lang/doc` 流中询问。
了解人们最常使用本参考手册做什么有助于我们将注意力集中在使这些部分尽可能完善上。
当然，如果您发现任何错误或非规范性的内容但没有特别指出，也请[提出 issue]。

[书]: ../book/index.html
[github issues]: https://github.com/rust-lang/reference/issues
[标准库]: std
[the Rust Reference repository]: https://github.com/rust-lang/reference/
[Unstable Book]: https://doc.rust-lang.org/nightly/unstable-book/
[cargo book]: ../cargo/index.html
[cargo reference]: ../cargo/reference/index.html
[示例]: example.rule.label
[表达式]: expressions.html
[提出 issue]: https://github.com/rust-lang/reference/issues
[临时对象的生命周期]: expressions.html#temporaries
[链接]: linkage.html
[rustc book]: ../rustc/index.html
[表义符]: notation.md
[Zulip]: https://rust-lang.zulipchat.com/#narrow/stream/237824-t-lang.2Fdoc
