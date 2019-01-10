# HTML的属性
* 首先，所有元素都可以具有属性
* href：一般都在`<a>`标签中使用
* src：一般使用在`<img>`标签中
* alt：当无法显示图像时，该属性指定要使用的替代文本。屏幕阅读器可以读取属性的值。**该alt属性是必需的。没有它，网页将无法正确验证。**
* lang：可以在`<html>`标记中声明文档的语言。语言是使用lang属性声明的。声明语言对于辅助功能应用程序（屏幕阅读器）和搜索引擎非常重要。
* title：将鼠标悬停在段落上时，title属性的值将显示为额外信息

# `<br />`
`<br>`是一个没有结束标记的空元素（`<br>`标记定义换行符）。空元素可以在开始标记中“关闭”，如`<br />`。HTML5不需要关闭空元素。但是，如果您需要更严格的验证，或者您需要通过XML解析器使您的文档可读，则必须正确关闭所有HTML元素

# 浏览器会自动添加的空格（边距）们
1. 标题前后自动添加空格（边距）
2. 段落前后自动添加空格（边距）
3. 将图像作为链接时，要设置border:0;以防止IE9（及更早版本）在图像周围显示边框。
注：`<pre>`元素内的文本以固定宽度字体（通常为Courier）显示，并保留空格和换行符。

# `<head>`
是元数据的容器，元数据就是html文本的数据，元数据不显示

# 颜色
1. 预定义的颜色名称：HTML支持140种标准颜色名称。
2. RGB：
* rgb（红色， 绿色，蓝色）。每个参数（红色，绿色和蓝色）定义0到255之间的颜色强度。
3. HEX：十六进制值表示颜色，同RGB
4. HSL：
* hsl（色调，饱和度，亮度）
* 色调是色轮上的度数，从0到360. 0是红色，120是绿色，240是蓝色。
* 饱和度是百分比值，0％表示灰色阴影，100％表示全彩色。
* 亮度也是百分比，0％是黑色，50％既不亮也不暗，100％是白色
5. RGBA
* RGBA颜色值是RGB颜色值的扩展，带有alpha通道 - 指定颜色的不透明度。RGBA颜色值指定为：
* rgba（红色， 绿色，蓝色，alpha），alpha参数是介于0.0（完全透明）和1.0（完全不透明）之间的数字
6. HSLA
* HSLA颜色值是HSL颜色值的扩展，带有alpha通道 - 指定颜色的不透明度。HSLA颜色值指定为：
* hsla（色调， 饱和度，亮度，alpha），alpha参数是介于0.0（完全透明）和1.0（完全不透明）之间的数字

# HTML链接
## 颜色
可以使用CSS更改默认颜色，在伪类中修改。如a:link，a:visited，a:hover，a:active
## target属性
该target属性指定打开链接文档的位置。target属性可以具有以下值之一：
* _blank - 在新窗口或选项卡中打开链接的文档
* _self - 在单击的同一窗口/选项卡中打开链接的文档（这是默认设置）
* _parent - 在父框架中打开链接的文档
* _top - 在窗口的完整正文中打开链接的文档
* framename - 在命名框架中打开链接文档
* 如果您的网页被锁定在框架中，您可以使用target="_top"以突破框架
## 书签
用id与href完成

# HTML图像
图像映射：具有可点击区域的图像
```
<img src="workplace.jpg" alt="Workplace" usemap="#workmap">

<map name="workmap">
  <area shape="rect" coords="34,44,270,350" alt="Computer" href="computer.htm">
  <area shape="rect" coords="290,172,333,250" alt="Phone" href="phone.htm">
  <area shape="circle" coords="337,300,44" alt="Coffee" href="coffee.htm">
</map>
```
# 不常用标签
### 引文`<q>`&`<blockquote>`
* `<q>`用于简短引用，浏览器通常在`<q>`元素周围插入引号
* `<blockquote>`表示从另一个源引用的部分。浏览器通常缩进`<blockquote>`元素。格式为：`<blockquote cite=""></blockquote>`
### 缩写`<abbr>`
* `<abbr>`元素定义缩写或首字母缩略词。标记缩写可以为浏览器，翻译系统和搜索引擎提供有用的信息。例如`<abbr title="World Health Organization">WHO</abbr>`
### 地址`<address>`
* `<address>`元素定义文档或文章的联系信息（作者/所有者）。该`<address>`元件通常被显示在斜体。大多数浏览器会在元素之前和之后添加换行符。
### 作品标题`<cite>`
* `<cite>`元素定义作品的标题。浏览器通常`<cite>`以斜体显示元素。
### 双向覆盖`<bdo>`
`<bdo>`元素定义了文字显示方向。如`<bdo dir="rtl">This line will be written from right to left</bdo>`

# 不常用标签
### 引文`<q>`&`<blockquote>`
* `<q>`用于简短引用，浏览器通常在`<q>`元素周围插入引号
* `<blockquote>`表示从另一个源引用的部分。浏览器通常缩进`<blockquote>`元素。格式为：`<blockquote cite=""></blockquote>`
### 缩写`<abbr>`
* `<abbr>`元素定义缩写或首字母缩略词。标记缩写可以为浏览器，翻译系统和搜索引擎提供有用的信息。例如`<abbr title="World Health Organization">WHO</abbr>`
### 地址`<address>`
* `<address>`元素定义文档或文章的联系信息（作者/所有者）。该`<address>`元件通常被显示在斜体。大多数浏览器会在元素之前和之后添加换行符。
### 作品标题`<cite>`
* `<cite>`元素定义作品的标题。浏览器通常`<cite>`以斜体显示元素。
### 双向覆盖`<bdo>`
`<bdo>`元素定义了文字显示方向。如`<bdo dir="rtl">This line will be written from right to left</bdo>`