# FastBuilder Pro usage

本文章将教你机智地使用FastBuilder Pro.

## 连接建立

FastBuilder Pro的服务端和客户端允许在不同设备运行，当然要在同一局域网内．

> 设备指用户的手机/电脑/平板等物品，同一局域网指两台设备共同使用一个Wifi.

如果担心后台总是被系统吞，可以尝试在第一台设备运行FB ，另一台设备连接．

### Tips: 

- 如果是单设备，可以使用localhost / 127.0.0.1 来代替内网IP
- 如果不同设备，必须使用内网IP
- 如果连接失败，建议检查后台的工作情况，是否被系统冻结/Kill，若出现该情况，请重新启动进程(记得系统设置后台无限制)，然后尝试重新连接

## 命令规范

### Shell 的本质

> shell可以理解为一个外壳(你理解为衣服也行)，它负责用户与FastBuilder的交互，接收用户的命令，然后把这些命令转换为FastBuilder能够理解的语言，生成对应的命令列表，命令列表会告诉Minecraft将要做什么．

Minecraft有自己的命令，FastBuilder也有，但是他和Minecraft的命令有很大差异．

#### 第一条FastBuilder命令

```shell
round -r 10 -f y -h 1 -b tnt -d 0
```

这段命令的参数有什么含义?

- round : 子程序名，可理解为将要使用的功能，round就是圆
- -r : 参数(Flags) : 一般的，FB 命令的参数后面应该有一个值，这里的-r参数表示半径(radius)，表示这个圆的半径为10
- -f : 同样的，它也是参数，它表示这个圆的方向(Facing)，表示该圆的方向水平朝向Y轴
- -h : 表示高度的参数
- -b 和 -d : 很容易联想到，b = Block, d = Data, 表示该建议将由特殊值为0的方块组成

好了，你已经学会基本的命令语法了，尝试自己解释一下下面的命令会生成什么:

- gen --exp (z/2)^2+x^2+(5*y/4-sqrt(abs(x)))^2<0.6 --hollow --split -m tnt:0,1 stone:0,2 glass:0,1 --filter glass:0 | sphere --radius 3 2 -b stained_glass 
- round -r 5 -f x -h 10 -b diamond_block -d 0

#### 短参数/长参数

一般的，参数设计都是取其说代表内容的英文名

- radius (半径) : 一般代表建筑的半径(-r)
- facing: (方向) : 一般代表建筑的方向(-f)
- length / width / height : 长度，宽度，高度(-l / w/ h)

使用长参数更好表达命令的含义(--)，使用短参数便于书写(-)

举个例子，这两个命令是等价的:

```shell
round --radius 5 --facing y --height 10 --block tnt -data 0
round -r 5 -f y -h 10 -b tnt -d 0 
```



#### 预设值

某些参数如果不书写，会使用默认值，比如data默认是0.

#### 布尔值

部分参数不需要填写数值，那它可能是个逻辑参数．仅表示'是'(True)和'否'(False)，如果不加上该参数．表示false，加上了则表示true.

```shell
round -r 100 -h 10 -b iron_block --split
```

--split表示使用分区建造，更多布尔参数可以查阅文档

### 命令类型

FastBuilder的命令分为三种类型

- 信息获取命令
- 几何命令
- 功能命令

#### 信息获取

```shell
get -t <Target || Position> 
```

获取坐标，这是一个非常重要的命令，用于获取信息，一般用于获取建筑中心/边角坐标，可以缩写为get

可选的Target: 

- pos:建筑中心坐标
- begin/end:范围坐标

#### 帮助

可以快速获取某个命令的参数文档

```shell
help --list <Function>
```

#### 建筑命令

建筑命令是FB的核心功能,目前FastBuilder支持以下建筑命令,使用方法大同小异,可以通过help命令查看详细用法

- round / cylinder
- circle 
- sphere
- ellipse
- ellipsoid
- oblong
- line

#### 功能命令

常见的功能命令有(Pro only):

- schematic: 加载一个以schematic格式存储的建筑
- print: 文字打印
- paint:图片绘制
- nbt:加载一个以nbt格式存储的建筑
- script_loader: 脚本加载器
- gen: 根据数学表达式生成建筑
- acme:加载一个以mcacblock格式存储的建筑
#### 建筑生成命令
schematic / nbt / acme / paint 使用方法相似,都只需要指定路径
```shell
# 基本格式
schematic / nbt / acme / paint -p <filePath>
# Example
schematic -p /home/caimeo/schematic/test.schematic
paint -p /home/caimeo/Pictures/nude/01.png
```
#### gen

gen命令可以说是FB Pro最强大的功能之一了, 你可以使用gen生成几乎任何几何体

```shell
# 先设定范围
get -t begin
get -t end
# 基本格式
gen --exp <Expression> -t <Target>
```

- --exp : 数学表达式,语法请查看[Expression Syntax](ExpressionSyntax)
- -t : 坐标轴算法,可选参数
  - r : 使用MC默认坐标轴
  - o : 使用原点(0,0,0)位置设定为玩家位置或选区第一选择点的原始坐标，依设置而定
  - 如果不使用标签，坐标会被正常化至-1..1
- --hollow: 若填写,将会生成空心几何体
##### 变量

- x,y,z : 坐标
- pi,e : 数学常量

##### Example

```shell
# 生成一个外半径0.75，内半径0.25的环面
gen --exp (0.75-sqrt(x^2+y^2))^2+z^2<0.25^2
# 空心树
gen --exp (0.5+sin(atan2(x,z)*8)*0.2)*(sqrt(x*x+z*z)/0.5)^(-2)-1.2<y
 -b log
# 心形
gen --exp (z/2)^2+x^2+(5*y/4-sqrt(abs(x)))^2<0.6
```

#### print

Print允许用户打印文字,支持OpenType的任意字体

```shell
print -p <fontPath> -w <Width> -h <Height> --szie <fontSize> -t <Text>
```

- -p : 字体路径
- -w : 最大宽度,可不写
- -h : 最大高度,可不写
- --size: 字体大小
- -t : 要打印的文本

#### ScriptLoader

Coming Soon

