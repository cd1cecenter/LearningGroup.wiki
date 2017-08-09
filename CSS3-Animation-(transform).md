## CSS3 Animation简单介绍
***

**CSS3 Animation**与**Flash**, **JavaScript**, **jQuery**, **Canvas**绘制动画有所不同，**CSS3 Animation**只应用在页面上已存在的**DOM**元素上，而且他跟**Flash**和**JavaScript**以及**jQuery**制作出来的动画效果不一样，因为我们使用CSS3的Animation制作动画我们可以省去复杂的js, jquery代码（对于不懂js的人来说是件好事）；

**CSS3 Animation**不足之处就是有点**简单粗糙**，如果想要制作比较好的动画，建议还是使用flash或js等。虽说CSS3 Animation制作出来的动画**简单粗糙**，但是值得一学。

制作动画的三个属性：
1. transform（变形）
2. transition（转换、过渡）
3. animation（动画）

### transform
***

语法：

`transform ： none | <transform-function> [ <transform-function> ]* `

也就是：

`transform: rotate | scale | skew | translate | matrix;`

`none` 表示不进行变换；

`<transform-function> [ <transform-function> ]*` 表示一个或多个变换函数，以空格分开；

换句话说就是我们同时对一个元素进行transform的多种属性操作，例如rotate、scale、translate三种，但这里需要注意的是以往我们叠加效果都是用逗号（“，”）隔开，但transform中使用多个属性时却需要有**空格隔开**。

**transform不同浏览器内核语法**
```
  //Mozilla内核浏览器：firefox3.5+
  -moz-transform: rotate | scale | skew | translate ;
 //Webkit内核浏览器：Safari and Chrome
  -webkit-transform: rotate | scale | skew | translate ;
 //Opera
  -o-transform: rotate | scale | skew | translate ;
 //IE9
  -ms-transform: rotate | scale | skew | translate ;
 //W3C标准
  transform: rotate | scale | skew | translate ;
```

1. **rotate(旋转)**

`rotate(<angle>)`：指定的角度参数对原元素指定一个2D rotation，需先有transform-origin属性的定义。

2. **scale(缩放)**

  与translate相似，也有三种情况：s
* `cale(x,y)` 使元素水平方向和垂直方向同时缩放（也就是X轴和Y轴同时缩放）；
* `scaleX(x)` 元素仅水平方向缩放（X轴缩放）；
* `scaleY(y)` 元素仅垂直方向缩放（Y轴缩放）；
  
它们具有相同的**缩放中心点**和**基数**，其中心点就是元素的中心位置，缩放基数为1，如果其值大于1元素就放大，反之其值小于1，元素缩小。

3. **skew(扭曲)**

* `skew(x,y)` 使元素在水平和垂直方向同时扭曲（X轴和Y轴同时按一定的角度值进行扭曲变形）；
* `skewX(x)` 仅使元素在水平方向扭曲变形（X轴扭曲变形）；
* `skewY(y)` 仅使元素在垂直方向扭曲变形（Y轴扭曲变形）；

**skew**是用来对元素进行扭曲变行，第一个参数是水平方向扭曲角度，第二个参数是垂直方向扭曲角度。其中第二个参数是可选参数，如果没有设置第二个参数，那么Y轴为0[deg](http://www.phpstudy.net/css3/units/angle/deg.htm)。

E.g. `transform:skew(30deg, 10deg)`

同样是以元素中心为基点，可以通过transform-origin来改变元素的基点位置。

4. **translate(移动)**

* `translate(x, y)` 水平方向和垂直方向同时移动（也就是X轴和Y轴同时移动）；
* `translateX(x)` 仅水平方向移动（X轴移动）；
* `translateY(Y)` 仅垂直方向移动（Y轴移动）;

5. **matrix(矩阵)**

`matrix(<number>, <number>, <number>, <number>, <number>, <number>)` ： 以一个含六值的(a,b,c,d,e,f)变换矩阵的形式指定一个2D变换，相当于直接应用一个[a b c d e f]变换矩阵。就是基于水平方向（X轴）和垂直方向（Y轴）重新定位元素, 没有深入研究， 有兴趣可以自己去试试。


***

## transform-origin

在进行transform动作之前可以改变元素的基点位置，因为元素默认的基点是其中心位置，换句话说如果没有使用transform-origin改变元素基点的位置，transform进行rotate,translate,scale,skew,matrix等操作都是以元素自己中心位置进行变化的。

如果需要在不同的位置对元素进行这些操作，那么就需要使用transform-origin来对元素进行基点位置改变，使元素基点不在是中心位置，以达到你需要的基点位置。

**各种浏览器内核下的语法**

```
  //Mozilla内核浏览器：firefox3.5+
  -moz-transform-origin: x y;
  //Webkit内核浏览器：Safari and Chrome
  -webkit-transform-origin: x y;
  //Opera
  -o-transform-origin: x y ;
  //IE9
  -ms-transform-origin: x y;
  //W3C标准
  transform-origin: x y ;
```