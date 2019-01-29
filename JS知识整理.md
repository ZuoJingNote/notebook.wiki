# javascript简介
## javascript历史回顾
Netscape navigator公司希望通过javascript来在客户端完成一些数据验证，随后微软推出JSscript，为了标准化，于是TC39定义了名为ECMAscript的新脚本语言标准。
## javascript是什么
一种客户端语言， 与浏览器窗口及其内容等几乎所有方面的交互能力。处理复杂的计算和交互，拥有闭包，匿名函数，元编程等特性。
## javascript与ECMAscript的关系
JavaScript由三部分组成：
* 核心（ECMAScript）
与web浏览器没有依赖关系，并不包含输入和输出的定义。规定了下列组成部分：
   1. 语法
   2. 类型
   3. 语句
   4. 关键字
   5. 保留字
   6. 操作符
   7. 对象
* 文档对象模型（DOM）
   1. 是针对XML，用于HTML的API。DOM把整个页面映射为一个多层节点结构，这些节点又包含着不同类型的数据。借助DOM提供的API，开发人员可以自如地删除、添加、替换或修改任何节点。开发人员可以不重新加载网页，修改其外观和内容。负责制定web通信标准的W3C开始着手规划DOM。
   2. DOM级别：
      * 1级（映射文档结构）:
         * DOM核心:如何映射基于XML的文档结构，简化对文档中任意部分的访问和操作。
         * DOM HTML：针对HTML的对象和方法。
      * 2级（鼠标和用户界面时间、范围、遍历、支持CSS、DOM核心经过扩展开始支持XML命名空间）：
         * DOM Views:定义了跟踪不同文档视图的接口
         * DOM Events：定义了事件和事件处理的接口
         * DOM Style：定义了基于CSS为元素应用样式的接口
         * DOM Traversal and Range：定义了遍历和操作文档树的接口
      * 3级：
         * 以统一方式加载和保存文档的方法：在DOM Load and Save模块中定义
         * 验证文档的方法:在DOM Validation模块中定义
         * 支持XML 1.0规范
* 浏览器对象模型（BOM）
   * 开发人员使用BOM可以控制浏览器显示的页面以外的部分。只用来处理浏览器窗口和框架。下面是一些针对浏览器的javascript扩展：
      * 弹出新浏览器窗口的功能
      * 移动、缩放和关闭浏览器窗口的功能
      * 提供浏览器详细信息的navigator对象
      * 提供浏览器所加载页面的详细信息的location对象
      * 提供用户显示器分辨率详细信息的screen对象
      * 对cookie的支持
      * 像XMLHttpRequest和IE的ACtiveXObject这样的自定义对象     
# 在HTMl中使用JavaScript