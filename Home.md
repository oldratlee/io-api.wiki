IO API设计
=======================

博文[A generic input/output API in Java](http://www.jroller.com/rickard/entry/a_generic_input_output_api)(by Rickard Öberg)中给出了一个通用`Java` `IO` `API`设计，并且有`API`的`Demo`代码。

更重要的一点是，这篇文章给出实现这个`API`设计本身的步骤和过程，这让`API`设计实现过程有了条理。文中示范了从 普通简单实现 整理成 正确分解、可以复用、可扩展的`API`设计 的过程。
这个很值得理解和学习！

设计偏向是艺术，一个赏心悦目的设计，尤其是`API`设计，旁人看来多是妙手偶得的感觉，如果能有些章可循真是一件好事。
给出 _**减少艺术的艺术工作量**_ 的方法的人是大师。

原文中只给出设计的

- 发展思路
- 关键接口
- 典型的使用方式。

没有给出实现细节，看起来可能比较费力。（细致的分解后的设计往往比较抽象，不容易快速理解）所以我写了一篇简单的分析。

- 翻译了这篇博文：[【译】Java的通用I/O API](https://github.com/quickhack/translations/tree/master/generic-io-api-in-java-and-api-design)
- 简单地实现API并作了分析：[[用Java I/O API设计练习的分析和总结|java-api-design-exercise]]。
- 我在组内分享时的PPT：[[API设计实例分析|ApiDesignSampleStudy.pptx]]

API设计的进一步学习资料
------------------------------

### 简单资料

* How to Design a Good API and Why it Matters(by Joshua Bloch) 【[[本地下载|How-to-Design-a-Good-API-and-Why-it-Matters(by-Joshua-Bloch).pdf]]】  
<http://lcsd05.cs.tamu.edu/slides/keynote.pdf>
* Google Search  
<http://www.google.com.hk/search?&q=api+design>

### 系统书籍

* The Little Manual of API Design 【[[本地下载|The-Little-Manual-of-API-Design.pdf]]】  
<http://chaos.troll.no/~shausman/api-design/api-design.pdf>
* [Practical API Design: Confessions of a Java Framework Architect](http://www.amazon.com/Practical-API-Design-Confessions-Framework/dp/1430243171)     
中文版：[《软件框架设计的艺术》](http://book.douban.com/subject/6003832/)
* [Framework Design Guidelines: Conventions, Idioms, and Patterns for Reusable .NET Libraries (2nd Edition)](http://www.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613)     
中文版：[.NET设计规范](http://book.douban.com/subject/4805165/)
