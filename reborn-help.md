# Reborn版使用文档
* 注：~~画删除线的项~~为不存在之功能/别称。
## FBReborn 命令使用例
```/fb round -r 3```  
下文之介绍将省去`/fb `前缀。
## 参数列表
* Note: position can be changed by `get pos` or `let pos`, default block can be changed by `let block`, default data value can be changed by `let data`.

| Internal Name | Argument | ~~Full Argument~~ | Possible Values | Default Value |
| :---: | :---: | :---: | :---: | :---: |
| `errorStatus`:`FBCommandReturn` | - | - | `{OK, InvalidInput, InvalidDirection, InvalidShape, IsGetPos, NotFoundError, NoBuildOutput, InternalError, ShowAbout}` | `OK` |
| `x`:`int` | - | - | Any Integer | `0` |
| `y`:`int` | - | - | Any Integer | `0` |
| `z`:`int` | - | - | Any Integer | `0` |
| `block`:`std::shared_ptr<std::string>` | `-b` | - | Any String | `iron_block`* |
| `data`:`unsigned short` | `-d`,`-bd` | - | Any Unsigned Short | `0`* |
| `accuracy`:`double` | `-a` | - | | `50` |
| `height`:`double` | `-h` | - | | `1` |
| `length`:`double` | `-l` | - | | `2` |
| `width`:`double` | `-w` | - | | `2` |
| `shape`:`FBShape` | `-s` | - | `{Hollow:"hollow",Solid:"solid"}` | `Hollow` |
| `direction`:`FBDirection` | `-f` | - | `{x:'x',y:'y',z:'z'}` | `y` |
| `tick`:`unsigned int`(DEPRECATED) | `-t` | - | | `500` |
| `fb`:`FastBuilder` | - | - | `FastBuilder *` | `globalFastBuilder.get()` |
| `path`:`std::string` | `-z`,`-p` | - | | - |
# 几何命令
## 圆&圈
圆和圈命令是最简单的命令之一,它们的区别在于是否空心,命令和参数如下:

- `-r` ~~`--radius`~~ 圆或圈的半径

- ~~`-h` `--height` 圆或圈的高度~~

- `-f` ~~`--facing`~~ 朝向,可选值有x,y,z

  格式:
  `round/circle -r 半径:double -f 方向:FBDirection -h 高度:int`

  高度默认值为1,可以不写.更改高度~~可以实现圆柱.~~
## 球
(Sphere)球体也是比较常见的几何体.和圆一样,也需要半径,不同的是,球有形状参数,可指定生成实心或空心球,不指定将生成空心球

  格式:
  `sphere -r 半径:double -s 形状:FBShape`
## 椭圆
(Ellipse)椭圆有4个参数:

- `-h` 高度,更改可以生成椭圆柱(搞砸了)
- `-l` 长度
- `-w` 宽度
- `-f` 朝向,可选值有x,y,z
  格式:
  `ellipse -l 长度:double -w 宽度:double -h 高度:double -f 方向:FBDirection`
## 椭球
(Ellipsoid)椭球有3个参数

- `-h` 高度
- `-l` 长度
- `-w` 宽度
  格式:
  `ellipsoid -l 长度:double -w 宽度:double -h 高度:double

## 圆环
(Torus)圆环有以下参数

- `-r` 半径
- `-l` 宽度(环半径)
- `-f` 朝向,可选值有x,y,z
- `-a` 精度
  格式：
  `torus -r 10 -l 3 -f y -a 100`
### 余下方法不进行介绍，自行探索：

| Name | Arguments |
| :---: | :---: |
| `cone` | `-f`,`-h`,`-r`,`-a` |
| `pyramid` | `-r`,`-h` |
| `ellipticTorus` | `-r`,`-a`,`-l`,`-w` |
| ~~***~~ | ~~`-p`/`-z`~~ |
### ~~听说FBReborn还隐藏着一个绘图功能~~