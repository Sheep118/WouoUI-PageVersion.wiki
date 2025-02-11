## 移植说明

### 本项目的文件说明

```markdown
|---Csource(这个文件夹是WouoUIPage最主要的源代码文件，移植时主要用这里面的几个文件)
	其中WouoUI_user.c/h是用户使用接口编写的UI文件，目前里面编写了一个简单的例子，开发自己的界面是可以用这个例子做更改
|---HardwareTestingDevice(这个文件夹存在着我所用来测试WouoUI Page版的相关硬件资料)
	|---HardWare1.0_air001(用于测试WouoUIPage的第一版的硬件以air001作为主控，不过内存比较小之后会考虑更换，与第一版相关的硬件资料就都放在这个文件夹下，之后版本的文件夹也会遵从这样的命名方式HardWarex.0_主控)
|---ProjectExamples  (这个文件夹内放着使用WouoUIPage的工程的参考，按主控的类型划分，为移植时提供一些参考)
|---Image (存放一些展示用的图片)
|---SoftWare(取模软件和说明)
```

### 源文件组(CSource文件夹)

WouoUIPage版源代码非常简单(CSource文件夹下)，按功能可以划分为以下几部分

|           代码文件            |                             作用                             |
| :---------------------------: | :----------------------------------------------------------: |
| WouoUI_conf.h/WouoUI_common.h |  配置文件，定义屏幕宽高、字体等参数/内部通用的一些函数和宏   |
|        WouoUI_font.c/h        |                        字体文件和数组                        |
|        WouoUI_anim.c/h        |                        非线性动画实现                        |
|        WouoUI_msg.c/h         |                      输入消息队列的实现                      |
|       WouoUI_graph.c/h        |             图形层，提供基本的图形和字符绘制函数             |
|      **WouoUI_page.c/h**      |          **提供了Title\List\Wave三个基本的全页面**           |
|      **WouoUI_win.c/h**       |    **提供了Msg\Conf\Val\Spin\ListWin五种基本的弹窗页面**     |
|        **WouoUI.c/h**         |                 **核心状态机和UI调度的代码**                 |
|        WouoUI_user.c/h        | 用户UI文件，内实现了一个使用WouoUIPage版提供接口实现的一个UI的样例 |

### 快速上手

直接使用提供的UI用例放在128*64屏幕单色屏上的话，只需要下面四步

1. 准备一个测试无误的OLED屏幕的读写工程，将CSource下的文件添加进自己的工程，并在主函数中include `WouoUI.h` `WouoUI_user.h` 。
2. 在OLED硬件初始化完成后使用  `WouoUI_AttachSendBuffFun` 函数绑定自己的OLED屏幕刷新函数，自己刷新函数需要接收一个`uint8_t [8][128]`的数组 ,并将这个数组发送至OLED内部的显存中。
3. 在主循环前调用 `TestUI_Init()` ，在主循环中（间隔一段时间或者）直接循环调用`TestUI_Proc()`函数即可。
4. 根据自己的输入设备，调用 `WOUOUI_MSG_QUE_SEND` 向UI发送对应的消息。

### 移植大致流程

移植时，可以参考ProjectExamples文件夹下的工程(注意最新版本请参考PC_Simulate和stm32版本的工程例子)

1. 将上述说明的WouoUIPage的源文件包含在工程中。

2. 在WouoUI_conf.h中自己屏幕的尺寸修改对应的宏`WOUOUI_BUFF_WIDTH` 、 `WOUOUI_BUFF_HEIGHT`。

   >这两个宏确定了使用的屏幕缓存的大小，在代码中定义为：
   >
   >`#define UINT_DIVISION_CELL(a,b)  ((a + b - 1) / b)`
   >
   >`#define WOUOUI_BUFF_HEIGHT_BYTE_NUM UINT_DIVISION_CELL(WOUOUI_BUFF_HEIGHT,8) `
   >
   >`typedef uint8_t ScreenBuff[WOUOUI_BUFF_HEIGHT_BYTE_NUM][WOUOUI_BUFF_WIDTH];`
   >
   >即内部使用的缓存数组，是一个`[高度/8+1][宽度]` 的二维数组，即字节是竖着存放在buff中(这和一般的OLED的芯片内部的字节排布是一致的)，同时高度所需的字节数是`高度/8` 再向上取整得到的，字节序可以参考下图。

   ![buff字节排布](https://sheep-photo.oss-cn-shenzhen.aliyuncs.com/img/buff%E5%AD%97%E8%8A%82%E6%8E%92%E5%B8%83.png)

3. 根据自己使用的单色屏和自己使用的MCU完成一个缓存的刷新函数，函数原型如下 

   > `void FunSendScreenBuff(uint8_t array[WOUOUI_BUFF_HEIGHT_BYTE_NUM][WOUOUI_BUFF_WIDTH]);`
   >
   > **在指定UI后(如果没有指定，就是使用内部的默认UI对象)，使用 `WouoUI_AttachSendBuffFun` 函数，将上面实现的缓存到屏幕的刷新函数绑定到对应的UI上。**
   >
   > 这个函数需要实现将参数传入的数组的数据更新到单色屏上，数组的大小为 
   >
   > (这里建议硬件上使用SPI或者至少是硬件IIC，软件IIC刷新速率可能太慢，对动画效果有影响)


4. **在主循环或者每隔固定时间间隔调用`WouoUI_Proc` 这个函数。** **1.0.0版使用软件动态刷新后，在没有动画需要绘制时是会自动退出主状态机，只轮询消息输入的，不会浪费CPU的资源一直进行重绘**😉。

   ```c
   #define SOFTWARE_DYNAMIC_REFRESH    1   //使能软件动态刷新
   #define HARDWARE_DYNAMIC_REFRESH    0   //使能硬件动态刷新
   ```

4. 根据自己的需要实现`WouoUI_LOG` 这个日志打印接口，不实现也可以，主要用于打印提示一些可能的报错。

   基于EasyX的PC仿真中，使用的是printf，单片机上建议使用串口直接打印输出就可以了。

   ```C
   #define WOUOUI_LOG_ENABLE   
   #ifdef  WOUOUI_LOG_ENABLE
   #define WOUOUI_LOG(fmt,...)     printf(fmt,##__VA_ARGS__)
   #else
   #define WOUOUI_LOG(fmt,...)     
   #endif
   ```

OK ，到这里的话，就算移植结束了(基本上只要提供好接口函数就行了，因为基本没有改啥🤣)，可以开始使用WouoUIPage提供的接口了。