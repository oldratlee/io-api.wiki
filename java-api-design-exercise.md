_转自 个人博客[通用Java I/O API设计练习总结](http://oldratlee.com/493/tech/java/java-api-design-exercise.html) 和 自己在公司Blog[通用Java I/O API设计练习总结](http://code.alibabatech.com/blog/architecture_1489/java-api-design-exercise.html)。_

通用Java I/O API设计练习总结
===============================

博文[A generic input/output API in Java](http://www.jroller.com/rickard/entry/a_generic_input_output_api)中给出了一个通用Java IO API设计，并且有API的Demo代码。  
\# 这篇博文的译文见我的博文： [Java的通用I/O API][generic-io-api-in-java-and-api-design]。

博文中只给出设计的发展思路、关键接口、典型的使用方式。没有实现细节，看起来可能比较费力，（细致的分解后的设计往往比较抽象，不容易快速理解）。

做为练习，实现这个API。示例放在了<https://github.com/oldratlee/io-api>【[代码zip包](https://github.com/oldratlee/io-api/archive/master.zip)】，可以下载后在IDE中查看 :)

这里给出我的实现和说明，节省你一些理解的时间。
\# 在组内分享时的PPT：[[API设计实例分析|ApiDesignSampleStudy.pptx]]

一、实现展示
---------------------

### 关键接口的依赖关系图

[[interface-dependency.jpg|alt=依赖关系]]

### 接口的调用序列图

[[invocation-sequence.jpg|alt=调用序列]]

图中一些约定：

* 红色的方框：创建对象、清理资源 操作
* 蓝色的方法：核心接口上的方法 
* 红色的方法：IO的操作所在的方法 

注： [[UML图源文件|generic_io_uml.asta]]，使用[Astah](http://astah.net/download#community)绘制。

### 包的功能

- package com.oldratlee.io.core  
核心接口
- package com.oldratlee.io.core.filter  
实现的Filter功能的类
- package com.oldratlee.io.utils  
工具类
- package com.oldratlee.io.demo  
Demo示例的Main类

二、实现分析
----------------------

下面列一下序列图中的一些关键信息：

1. 客户负责创建Input、Output、调用input.transferTo(output)方法。
2. Input、Output负责初始化、清理资源；   
新建Sender、Receiver对象；    
调用Sender、Receiver方法，驱动实例的IO操作。

再回顾一下原作者的分析：

1. 客户代码，初始化了传输，要知道输入和输出的源。
1. 从输入中读的代码。
1. 辅助代码，用于跟踪整个过程。这些代码我希望能够重用，而不管是何种传输的类型。
1. 最后这个部分是接收数据，写数据。这个代码，我要批量读写，可以在第2第4部分修改，改成一次处理多行。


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
