# React学习笔记

## 概念

#### React理解
React用javascript书写HTML上的逻辑，主要用于view的实现  
可阅读[官方网站](http://facebook.github.io/react/)或者参考一些[中文教程](http://blog.csdn.net/rsspub/article/details/9003820)了解更多内容。 
#### React 元素(element)
React元素是用于呈现HTML结构的JavaScript对象。它们不会存在于浏览器中，只是用于描述浏览器中的元素，比如h1, div 或者 section等等

#### 模块（component）
理解什么是Web Component：以用户登录界面为例子：  
--登录窗口  
----登录输入框  
----登录按钮  
----注册按钮  

#### JSX
[JSX](http://facebook.github.io/react/docs/jsx-in-depth.html)是用于创建React元素和模块的技术，也可以理解为一种语言或者规范。相比于JS而言，JSX书写React更加看起来更加简洁、直观。
例如：`<h1>Hello, world!</h1>`

#### 虚拟DOM
虚拟DOM是一个JavaScript的树形结构，包含了React元素和模块。React通过渲染虚拟DOM到浏览器，使得用户界面得以显示。React也会观察虚拟DOM的变化，根据虚拟DOM自动地改变浏览器DOM元素。

## 主要内容
####渲染（render）
render 函数接受两个参数，一个是虚拟元素，一个是真实的DOM节点。  
例如：`React.render(<img src='http://owenyang0.github.io/img/background.jpg' />, document.body);`  
React就是获取到虚拟元素之后，将其插入到所给的节点之中。此时，在浏览器中便可以看到照片了。

####模块（component）
模块是React的核心与灵魂。它们可以自定义React元素。经常由单一的功能或者结构扩展而来。  
** createClass ** 该函数接受一个对象，实现了render 的函数。  

****
> 关于如何建立一个component的具体过程请参考React官网 http://facebook.github.io/react/docs/thinking-in-react.html

####属性（props）
属性可以认为是component的一些配置选项。它们以参数(arguments)的形式传递给模块，看起来就像HTML的属性(attributes)。  
例如：定义了一个CommentBox组件，可以设置他的text为 *good news*。`<CommentBox text="good news!" />`  
并且子component可以通过props使用父component里的数据

####状态（state）
状态对象是一个模块的内部对象。它会持有可变的数据。
** getInitialState ** 是状态初始化函数，它只在模块的整个生命周期中运行一次。
** this.setState ** 通过此函数可以来更新状态
** this.state ** 通过此函数来获得当前状态

#### 组合(Composition)
组合的意思是说，将小的分散的模块组成一个大的整体(模块的嵌套)。比如CommentList模块可以在CommentBox中使用.  