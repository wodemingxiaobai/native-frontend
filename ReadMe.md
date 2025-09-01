# 鼠标移动特效
思路是给鼠标移动数据加入回调，创建一个i标签，设置好该标签的位置，通过clientX，clientY获取，且设置该i标签的样式
比如说大小，背景，动画效果什么的，之后过段时间又删除该i标签，要注意事件的回调函数会自动传入event参数
华丽一点的话就在动画结束时让i标签乱飞transform: translate(var(--x),var(--y));
还要注意自定义属性的代码 i.style.setProperty('--x',getRandomPosition())
 pointer-events是设置该元素如何响应鼠标事件的比如说在i标签中写上 pointer-events: none;
 表示不理会发生在i标签上的鼠标事件，这样鼠标不小心点到i标签也没用