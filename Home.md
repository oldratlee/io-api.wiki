博文[A generic input/output API in Java](http://www.jroller.com/rickard/entry/a_generic_input_output_api)(by Rickard Öberg)中给出了一个通用Java IO API设计，并且有API的Demo代码。更重要的一点是，这篇文章给出实现这个API设计本身的步骤和过程，这让API设计实现过程有了条理。文中示范了从 普通简单实现 整理成 正确分解、可以复用、可扩展的API设计 的过程。这个很值得理解和学习！   
PS: 设计偏向是艺术，一个赏心悦目的设计，尤其是API设计，旁人看来多是妙手偶得的感觉，如果有些章可循真是一件好事。给出 _**减少艺术的艺术工作量**_的方法的人是大师。 

原文中只给出设计的发展思路、关键接口、典型的使用方式。没有实现细节，看起来可能比较费力。（细致的分解后的设计往往比较抽象，不容易快速理解。）我写了一篇简单的分析。

- 翻译了这篇博文：[[【译】Java的通用I/O API|generic-io-api-in-java-and-api-design]]。
- 简单地实现API并作了分析：[[用Java I/O API设计练习的分析和总结|java-api-design-exercise]]。  
- 我在组内分享时的PPT：[[API设计实例分析|ApiDesignSampleStudy.pptx]]

可以进一步学习API设计的资料
------------------------------

* How to Design a Good API and Why it Matters(by Joshua Bloch) 【[[本地下载|How-to-Design-a-Good-API-and-Why-it-Matters(by-Joshua-Bloch).pdf]]】  
<http://lcsd05.cs.tamu.edu/slides/keynote.pdf>
* The Little Manual of API Design 【[[本地下载|The-Little-Manual-of-API-Design.pdf]]】  
<http://chaos.troll.no/~shausman/api-design/api-design.pdf>
* Practical API Design: Confessions of a Java Framework Architect  
<http://www.amazon.com/Practical-API-Design-Confessions-Framework/dp/1430243171>  
这本书已经出了中文版：[《软件框架设计的艺术》](http://book.douban.com/subject/6003832/)
* Google Search  
<http://www.google.com.hk/search?&q=api+design>
