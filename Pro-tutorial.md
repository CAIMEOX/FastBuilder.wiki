# 专业版购买前须知及安装使用教程

目录：
 - 一、[购买前须知](#一购买前须知注意)
 - 二、[基本概念/知识介绍](#二基本概念知识介绍)
 - 三、[前置条件](#三前置条件)
   -   [安卓 Android](#安卓-android)
   -   [Windows/Linux/macOS/Unix](#windowslinuxmacosunix)
   -   [iOS 11.0-12.4](#ios-110-124)
   -   [iOS 9.x及更高](#ios-9x及更高)
 - 四、[安装FastBuilder Pro及需要的运行环境](#四安装fastbuilder-pro及需要的运行环境)
   -   [Android/macOs/Linux/Unix/iOS(11.0-12.4) 中国大陆](#androidmacoslinuxunixios110-124-%E4%B8%AD%E5%9B%BD%E5%A4%A7%E9%99%86)
   -   [Android/macOS/Linux/Unix/iOS(11.0-12.4)](#androidmacoslinuxunixios110-124)
   -   [Windows](#windows)
 - 五、[启动并开始使用FastBuilder Pro](#五启动并开始使用fastbuilder-pro)
   -   [Android](#android)
   -   [Windows](#windows-1)
   -   [macOS](#macos)
   -   [iOS(11.0-12.4)](#ios-110-124-1)
 - 六、[特别注意](#六特别注意)
 - 七、[常见错误](#七常见错误)
   -   [游戏中连接，显示无法连接到服务器？](#游戏中连接显示无法连接到服务器)
   -   [游戏中连接，显示连接已关闭？](#游戏中连接显示连接已关闭)
   -   [游戏中连接成功，但没有任何反应？](#游戏中连接成功但没有任何反应)
   -   [游戏中连接成功，但试图读取较大的文件时显示连接已关闭？](#游戏中连接成功但试图读取较大的文件时显示连接已关闭)
   -   [游戏中连接成功，但读取并搭建文件的过程中显示连接已关闭？](#游戏中连接成功但读取并搭建文件的过程中显示连接已关闭)
 - 八、[使用教程](#八使用教程)
   -   [建筑生成](#建筑生成)
        1. [nbt命令](#1-nbt命令)
        2. [schematic命令](#2-schematic命令)
   -   [像素画](#像素画)
 - 九、[卸载](#九卸载fastbuilder-pro)

## 一、购买前须知/注意

您需要在购买之前阅读[用户协议](../LICENSE.md)

(**重要**)消歧义：
   +   本工具并不能实现游戏作弊/服务器破坏。  
   +   本工具及其他类似工具不能实现（且不可能实现）**租赁服存档导入**，原因在于我的世界并未提供相关接口，非程序问题。FastBuilder Pro可以用于读取并在基岩版游戏中导入二进制建筑文件(.nbt)及蓝图建筑文件(.schematic)等文件的操作。  
   +   本工具基于Minecraft自带的WebSocket交互API接口进行开发，**不属于非法修改游戏程序的第三方软件(外挂)**，所有的接口均来自Mojang官方且得到维护支持，有关内容可参考[首页](/README.md)。

(**重要**)设备兼容性：
   +   iOS/iPad OS用户需注意：
       *   在最新版本（1.14.0-更高）的中国版**无法执行**<code>/wsserver</code> <code>/connect</code>命令，导致用户不能正常使用FastBuilder及其他类似工具。
       *   国际版及旧版的中国版仍然可以正常使用，请谨慎购买。
       *   需要注意的是，这不是也不会是FastBuilder的问题，无法使用的根本原因在于**中国版将如上命令禁用**，并非FastBuilder不兼容。
   +   华为用户需注意：
       *   我们的大量已购用户反馈，FastBuilder Pro及其安卓软件版本在**华为设备**上**运行**存在问题。
       *   但是华为**可以正常使用**FastBuilder Pro；即同一局域网下，在其他设备(如Windows)运行，华为设备连接。
       *   因此如果您使用**华为设备且没有其他系统的设备**，请谨慎购买，尽管我们有少量用户反馈华为可用，但是大部分用户反馈是不可用的。
       *   这不是也不会是FastBuilder的问题，无法使用的根本原因在于华为终端的WebSocket框架无效(Invalid WebSocket Frame)。

(**重要**)著作权相关：
   +   请勿选择购买盗版，我们的官方联系方式在主页给出，如因购买盗版而带来的任何损失(包括但不限于丢失数据等)我们拒绝承担责任。
   +   **尽管程序设计成了全英文提示语，但不代表我们不是中国人**，相当一部分盗版传播者认为我们是外国人从而随意更改盗用并声称是他们的作品，我们为早期的程序设计不当及保护不到位感到抱歉，但是这不应该成为大规模盗版的理由。
   +   本作品使用的API由Mojang的工作人员提供，就目前为止是全球第一个使用此API来制作并加以宣传的速建工具，并且我们也是国内第一个掌握此API的开发者，为了保证新社区的活跃性，我们选择了将一部分作品开源，如果您也希望进行MCWS工具的开发，可以参考我们第一个开源项目[EventLogger](https://github.com/mcpews/EventLogger)。
   +   我们无法阻止您选择更为廉价甚至可以免费获取的盗版，但是希望各位用户明白，我们中国缺少名扬世界的独立项目正是因为国人在吃国人的人血馒头；
   +   请勿使用FastBuilder Pro来导入**未经授权的著作**，每一个建筑作者都靠自己的体力及脑力劳动在社区生存，如果您使用其他人的建筑作品并加以盈利，会对整个游戏环境带来破坏。同时，如果建筑的著作权人追究责任，你应当且必须履行，并且我们不应为此承担任何责任。
   +   如果您觉得价格过于昂贵，可以向我们发起申请来免费获取资格，邮箱：support@fbpro.ws
       *   内容需要包含：申请人QQ、申请人学术水平、申请用途、申请感言，不限格式。
   +   网易《我的世界》中国版开发者及Minecraft Partners可以向我们申请免费的商业授权，开放面向开发者的免费商业授权之目的在于：活跃社区及提高创作效率
       *   内容需要包含：
           *   网易《我的世界》开发者：申请主体(团队/个人)、开发者名称、开发者平台邮箱、能够证明为账号主体的材料、代表作品(建筑)、申请用途、申请感言、申请人数(团队开发者需提供人数及各自的QQ联系方式，个人开发者无需声明人数)
           *   Minecraft Partners：申请主体(团队/个人)、开发者名称、能够证明为市场资源合作伙伴的材料、代表作品(建筑)、申请用途、申请感言、申请人数(团队开发者需提供人数及各自的QQ联系方式，个人开发者无需声明人数)

开发维护不易，请支持正版。

**关于建筑导出功能**

目前该功能处于测试阶段，可能存在不稳定现象（如文件中方块丢失等），使用该功能请自行承担风险。

## 二、基本概念/知识介绍

FastBuilder与其他类似工具的共同点在于，存在“客户端”与“服务端”概念。玩家运行游戏的手机，或者说玩家正在运行的游戏，就是客户端；FastBuilder就是服务端，远程向游戏发送操作命令来达到速建目的。

因此，服务端可以与客户端不在同一台设备上，只需要它们处于同一网络环境就可以正常使用。

但是由于使用命令行操作，需要用户具备如下基础：

1. 文件操作能力，能够理解路径和文件层级
2. 英语能力，能够认出‘Error’、‘Permission denied’、‘not found’等字眼并明白其含义
3. 能够区分全角符号与半角符号
4. (非必须，但最好会)在命令行界面输入并执行命令的能力

请确保您具备以上能力，避免因后续的各种麻烦而给我们带来不必要的服务时长。

## 三、前置条件

### 安卓 Android

1. 从[**Termux官网提供的下载渠道**](https://f-droid.org/packages/com.termux/)下载软件Termux，当前版本：[0.84](https://f-droid.org/repo/com.termux_84.apk)
2. **打开设置，给予Termux存储空间权限**

### Windows/Linux/macOS/Unix

1. 电脑需具备正常的网卡，以及连接到与需使用设备相同的局域网

### iOS 11.0-12.4

1. 设备需unc0ver越狱，未越狱可以使用[爱思助手](https://www.i4.cn)等工具进行越狱，您也可以通过搜索引擎[搜索unc0ver在线安装](https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=1&ch=&tn=baiduerr&bar=&wd=unc0ver%E5%9C%A8%E7%BA%BF%E5%AE%89%E8%A3%85)
2. 在Cydia中搜索并安装：wget、Node、MTerminal
3. 如寻求免越狱方法，请跟随**iOS 10.x及更高**

### iOS 9.x及更高

1. 如需安装FastBuilder Pro，请移步免费版安装教程；如需在电脑运行通用版本，请跟随Windows/Linux/macOS/Unix教程
2. iOS 9及之前的系统版本不支持

## 四、安装FastBuilder Pro及需要的运行环境

当你完成购买流程到FastBuilder Pro群后,

1. 登录[用户中心](https://fastbuilder.me)，确保账号可用。
2. 满足本教程上一条的前置条件。
### Android/macOS/Linux/Unix/iOS(11.0-12.4) 中国大陆
* 在中国大陆可以更快安装
1. Android打开Termux，macOS/Linux/Unix打开Terminal，iOS打开MTerminal(如果有倾向于使用其他终端也是可以的，本教程以MTerminal为例)
2. * 标准类Unix环境执行 `wget https://s.fastbuilder.cloud/installer.sh -O /tmp/installer.sh&&bash /tmp/installer.sh&&rm -f /tmp/installer.sh`
   * Android Termux环境执行 `wget https://s.fastbuilder.cloud/installer.sh -O ~/installer.sh&&bash ~/installer.sh&&rm -f ~/installer.js`
3. 按照提示完成安装。
### Android/macOS/Linux/Unix/iOS(11.0-12.4)

1. Android打开Termux，macOS/Linux/Unix打开Terminal，iOS打开MTerminal(如果有倾向于使用其他终端也是可以的，本教程以MTerminal为例)
2. * 标准类Unix环境执行 `wget https://fbpro.ws/installer.sh -O /tmp/installer.sh&&bash /tmp/installer.sh&&rm -f /tmp/installer.sh`
   * Android Termux环境执行 `wget https://fbpro.ws/installer.sh -O ~/installer.sh&&bash ~/installer.sh&&rm -f ~/installer.js`
3. 按照提示完成安装。

### Windows

1. 从用户中心下载安装器并安装。

## 五、启动并开始使用FastBuilder Pro
确保前置环境配置好且没有问题后

### 安卓 Android

1. 打开Termux
2. 执行 `~/fbpro`，此时显示“F”大字即为执行成功，如报错请确保前置环境配置正常
3. 按照显示的地址在游戏中输入<code>/connect 地址</code>，如FastBuilder Pro运行在你需要运行游戏的设备，则可以简化为<code>/connect localhost:16384</code>

### Windows

1. 打开桌面上的“FastBuilder Pro”，此时显示“F”大字即为执行成功，如报错请确保前置环境配置正常
2. 按照显示的地址在游戏中输入<code>/connect 地址</code>，如FastBuilder Pro运行在你需要运行游戏的设备，则可以简化为<code>/connect localhost:16384</code>

### macOS

1. 打开桌面上的“FastBuilder Pro”，或者按下`control+space(空格)`打开“聚焦搜索”（可能因设备或系统版本不同，快捷键有异），输入“Terminal”或“终端”，按下`return`执行 `~/fbpro`，此时显示“F”大字即为执行成功，如报错请确保前置环境配置正常
2. 按照显示的地址在游戏中输入<code>/connect 地址</code>，如FastBuilder Pro运行在你需要运行游戏的设备，则可以简化为<code>/connect localhost:16384</code>

### iOS 11.0-12.4

1. 打开Terminal
2. 执行 `~/fbpro`
3. 按照显示的地址在游戏中输入<code>/connect 地址</code>，如FastBuilder Pro运行在你需要运行游戏的设备，则可以简化为<code>/connect localhost:16384</code>

## 六、特别注意

### iOS 11.0-12.4

1. QQ下载文件通常位于/var/mobile/Containers/Data/Application/`{UDID}`/Documents/`{QQ号}`/FileRecv/，例如用户下载了文件“1.nbt”，那么改文件位于/var/mobile/Containers/Data/Application/`{UDID}`/Documents/`{QQ号}`/FileRecv/1.nbt，其中`{UDID}`与`{QQ号}`会发生变化，我们不建议您通过该路径进行文件读取；
   -   解决方案：例如用户下载了文件“1.nbt”，需“用其他应用打开”，选择Filza。外部导入到Filza的文件默认路径为/var/mobile/Documents，所以导入后的路径为/var/mobile/Documents/1.nbt
2. iOS后台机制可能不利于FastBuilder后台运行，因此您可以选择在Cydia安装Screen（bingner源）进行窗口管理（需要事先学习过screen操作，或参考下一条）
3. iOS后台机制可能不利于Minecraft后台运行，因此您可以选择在Cydia安装BackgrounderAction for CCSupport（软件源：akusio.github.io）并操作：
   -   安装并重新启动Springboard后，打开设置-控制中心-自定控制
   -   添加Toggle Background Mode
   -   打开游戏，在游戏中展开控制中心，找到图标并单击打开，即可设定后台运行，Terminal及其他软件亦可如此操作

### 通用技巧

FastBuilder Pro总是发生崩溃？来回重启非常麻烦？
1. 打开 cmd(Windows)/Termux(Android)/Terminal(iOS/macOS/Linux/Unix)
2. 执行`npm i supervisor -g`（在macOS及iOS上可能需要执行`sudo npm i supervisor -g`才能成功，会要求输入密码，iOS需前往Cydia安装sudo）
   - 2.1 iOS设置技巧
   -   -  2.1.1 安装Sudo后，打开Terminal
   -   -  2.1.2 执行`su`，会要求输入密码，默认密码`alpine`，注意，输入时是不显示你输入了多少字的！输入完毕后按下换行即可
   -   -  2.1.3 执行`visudo`，进入设置文件
   -   -  2.1.4 增加一行 `mobile ALL=(ALL) ALL`
   -   -  2.1.5 按住屏幕中间，出现Ctrl Lock字样后按下x，随后按下y，按下换行
   -   -  2.1.6 由于当前登录root账号，可以直接执行`npm i supervisor -g`。上方步骤用于将默认账户mobile设置为sudoer以便允许用户不访问root权限的情况下使用更高权限的命令，无需重复执行
   -   -  2.1.7 执行`su mobile`，切换回mobile用户，继续下一步
3. 执行`cd ~/pro`，进入FastBuilder Pro所在目录（iOS用户执行`cd ~/Documents/SubF`）
4. 执行`supervisor SubF.js`，即可运行FastBuilder Pro，同时运行自重启
5. 回到游戏中进行连接，如发生“连接已关闭”情况，可以等待自动重连或手动重连，无需手动重启FastBuilder
6. 结束可以按下ctrl+c来终止（iOS按住Terminal中间，出现Ctrl Lock后按c）

## 七、常见错误

**注：出现崩溃可以直接执行**`node SubF`**来重新启动**

### 游戏中连接，显示无法连接到服务器？
检查FastBuilder Pro是否正常运行，以及您输入的地址是否正确，如不处于相同设备请检查是否处在相同局域网
  - 查看FastBuilder Pro报错信息，如显示“Invalid Websocket frame”
     -   终端问题，建议从[**Termux官网提供的下载渠道**](https://f-droid.org/packages/com.termux/)下载软件Termux，并重新配置
     -   华为设备问题，华为可能存在不支持/无法运行的情况，建议更换设备

### 游戏中连接，显示连接已关闭？
查看FastBuilder Pro报错信息，如显示“Websocket is not open”，则是底层问题，可尝试执行<code>node SubF</code>重新运行FastBuilder，并在游戏中重新连接直到成功为止

### 游戏中连接成功，但没有任何反应？
这种情况通常发生在FastBuilder运行于Windows时，可以尝试在游戏中输入<code>/connect out</code>后重新连接，或回到FastBuilder按下<code>ctrl(control)+c</code>，输入<code>node SubF</code>重新运行并在游戏重新连接

### 游戏中连接成功，但试图读取较大的文件时显示连接已关闭？
通常情况下原因是内存不足，可以运行<code>node SubF --max-old-space-size=2048</code>来给FastBuilder Pro分配2G内存，单位MB，根据需要调整
   -   如通过安卓傻瓜式安装且使用`cd ~/ && ./fbpro`命令启动，则无需另行分配内存

### 游戏中连接成功，但读取并搭建文件的过程中显示连接已关闭？
建议参考上一问题，重试，如多次在同一个进度断开连接，则代表您读取的文件存在问题，请更换。

## 八、使用教程
在查看使用教程之前,我们建议先查看FastBuilder Free的[**教程**](./tutorial.md),因为这里的部分操作也会涉及到Free版

您可以连接成功后，在聊天框发送<code>help</code>来获取完整可用命令列表

### 建筑生成
大部分购买FastBuilder Pro的用户需要这些功能，建筑生成器带有nbt/schematic 生成器，允许用户从nbt和schematic文件中读取建筑到存档

#### 1. nbt命令

路径是nbt文件的路径

`nbt -z 文件路径`

#### 2. schematic命令

路径是schematic文件的路径

`schematic -z 文件路径`

### 像素画
像素画功能允许玩家读取图片并绘制到存档中,目前支持png格式.生成的像素画的大小为输入图片大小

命令格式: 

`paint -z 文件路径`

## 九、卸载FastBuilder Pro

### 安卓

执行`rm -rf ~/fbpro ~/fastbuilderpro`

### Windows/macOS/Linux/Unix

删除FastBuilder Pro的解压目录即可

### iOS 软件版

长按图标，等待图标右上角“x”标志出现后单击

### iOS

执行`rm -rf ~/Documents/SubF`

### iOS 傻瓜式安装

前往Cydia并卸载FastBuilder即可
