### element.getBoundingClientRect()
该方法返回一个含有top，left，right，bottom，width，height的对象，这里的top、left、right、bottom得到的是相对浏览器视口的坐标，如果希望得到相对于文档的坐标那么就需要加上 offsetLeft，和offsetTop ,这里得到的值是不包含外边距的，也就是说包含内容，内边距，和边框。
### element.getClientRects()
与getBoundingClientRect方法类似，返回一个对象，它针对行内元素，因为行内元素会被折行显示，也就会形成多个矩形块了，getClientRects返回数组，数组中每个元素的内容与getBoundingClientRect返回的结果类似，而此时使用getBoundingClientRect就会得到一个包含这多个矩形块的大矩形的信息。
###判定元素在某点
有时候我们需要根据判断某个坐标处都有什么元素，这个时候希望能用坐标来得到元素，那就可以使用下面这两个方法。
* document.elementFromPoint(x,y):得到这个位置的顶层元素
* document.elementsFromPoint(x,y):得到这个位置的所有元素
