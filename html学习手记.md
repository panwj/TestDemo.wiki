# HTML学习手记
html标签：超文本标记语言规定以<html>开始，以</html>结束组成。也可以理解为HTML网页规定的规则；也可以理解为一篇网页缺少了<html>就不叫HTML。同时网页中HTML标签需要加入DOCTYPE声明（<!DOCTYPE html> ）。这样网页CSS样式才能全能生效。

* <div/>标签默认占一行
* <span/>标签默认占一行
* span在html中常用的布局标签,与div标签区别在于，span随内容而占用高宽空间（紧贴内容），而一对div标签却占用一行
* ````java <a href="网址、链接地址" target="目标" title="说明">被链接内容</a> ````
![](http://www.divcss5.com/uploads/allimg/130111/1_130111155354_1.png)

Href值：
网址，网址一定加上http://+域名
相对路径，如htef="/abc/",代表本站内锚文本
target目标值如下：
_blank -- 在新窗口中打开链接 _parent -- 在父窗体中打开链接 _self -- 在当前窗体打开链接,此为默认值 _top -- 在当前窗体打开链接，并替换当前的整个窗体(框架页)

使用语法：
1、需要转到地方添加，<a href="#命名">文字</a>，注意href值是#开头+英文字母命名
2、需要在被转到位置添加，<span id="命名" name="命名"></span>，注意id和name值相同并且与a命名相同
常常看见我们页面底部点击 “回到顶部”链接就会转到网页顶部实现。
Exp：
1、首先我们在网页body内最上面添加一个<span id="top" name="top"></span>
2、我们再到body内，需要出现点击后转到顶部位置添加，<a href="#top">回到顶部</a>
* 换行标签  <br/>  <p/>也有换行，但换行后会留有一行空白