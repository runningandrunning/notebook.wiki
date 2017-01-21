### get ElementStyle  获取元素的样式
###### *行内样式
 elem.style.attribute 
###### *内联样式和外部样式
 window.getComputedStyle(elem,null).attribute;  ---非IE  
 elem.computedStyle.attribute   ---IE  