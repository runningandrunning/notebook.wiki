### client*,scroll*,offset*有关内容
##### 1、offset*
    * offsetWidth：width+padding+border
    * offsetHeight：height+padding+border  （如有滚动条加上滚动条的宽度或者高度）
    * offsetLeft：表示元素的左上角距离其第一个定位父辈元素的距离
    * offsetTop：表示元素的左上角距离其第一个定位父辈元素的距离
    * offsetParent：表示元素的定位父辈元素。也就是该元素的第一个定位为非 static 的父辈元素。
##### 2、scroll*
    * scrollWidth：获得元素的宽，包括不可见的部分
    * scrollHeight: 获得元素的高，包括不可见的部分 
    * scrollLeft: 获得滚动条的位置
    * scrollTop: 获得滚动条的位置
##### 3、client*
    * clientWidth：width+padding 
    * clientHeight：height+padding（如有滚动条不包括滚动条的宽度或者高度）
![](https://github.com/wy-ei/notebook/blob/master/js/images/offset.jpg)