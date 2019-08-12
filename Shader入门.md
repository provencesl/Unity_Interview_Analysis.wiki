Shader中文名：着色器。Unity Shader主要支持Navida的Cg语言。

Shader主要分为三类：
1）固定功能着色器
2）顶点着色器
3）表面着色器

Unity ShaderLab编写的基本语法：


要想在Unity Inspector中直接修改Shader，就需要Properties中添加属性
—Name("Display Name",type) =  defaultValue[{options}]

_Name - 属性的名字，简单说就是变量名，在之后整个Shader代码中将使用这个名字来获取该属性的内容
Display Name - 这个字符串将显示在Unity的材质编辑器中作为Shader的使用者可读的内容
type - 这个属性的类型，可能的type所表示的内容有以下几种：
Color - 一种颜色，由RGBA（红绿蓝和透明度）四个量来定义；
2D - 一张2的阶数大小（256，512之类）的贴图。这张贴图将在采样后被转为对应基于模型UV的每个像素的颜色，最终被显示出来；
Rect - 一个非2阶数大小的贴图；
Cube - 即Cube map texture（立方体纹理），简单说就是6张有联系的2D贴图的组合，主要用来做反射效果（比如天空盒和动态反射），也会被转换为对应点的采样；
Range(min, max) - 一个介于最小值和最大值之间的浮点数，一般用来当作调整Shader某些特性的参数（比如透明度渲染的截止值可以是从0至1的值等）；
Float - 任意一个浮点数；
Vector - 一个四维数；













（1）Color设置顶点颜色
Color(R,G,B,A):
Color[变量名]

（2）Lighting灯光开关
Lighting On/Off


(3) Material 材质
Material{Material Block}

(4)SetTexture命令




