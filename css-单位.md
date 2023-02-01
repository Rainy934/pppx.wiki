* 常用px，pt（96px = 72pt），rem(相对html font-size)，em（相对自身或者父元素font-size），常用于padding，margin设置
* 不常用ex（字体英文小写x高度），ch（字体数字0的宽度）
* 布局都是遵循逻辑像素布局（各设备的逻辑像素不同，一般需要做响应式布局），设备实际像素和逻辑像素的比值表现为，逻辑像素比
* 响应式布局手段，float布局（BFC），flex布局，grid布局
* 百分比单位相对，盒子模型相关属性相对父容器的宽高，boder-radius，translate相对自身的宽高
* 绝对定位相对外层最近一层非static定位的容器
* rem布局，临界值一般是设计稿边界
* viewport width=device-width，确定了网页宽度是设备逻辑宽度
* BFC，相邻box，上下外边距重叠（建议用padding代替margin），float元素无法撑起高度，容器高度塌陷；解决方法，包裹单独BFC，清除浮动方式overflow: hidden;