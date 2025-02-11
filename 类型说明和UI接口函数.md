# 接口函数的使用

这个部分会说明一部分构建UI可能用到的结构体类型(类)和一些函数。构建的时候也参考WouoUI_user.c/.h的实现。

## 类(结构体类型)

### 总体介绍

一共有8种页面类型，包括三个全页面类型和五个弹窗页面类型 ： 

- 磁贴页面`TitlePage` 

- 列表页面`ListPage` 

- 波形页面`WavePage` 

- 消息弹窗`MsgWin` 

- 确认弹窗`ConfWin` 

- 用于整数调节的数值条弹窗`ValWin`

- 用于浮点数(实际是定点数)调节的微调弹窗`SpinWin` 

- 用于字符串选择的列表弹窗`ListWin`   

  另外还有3个比较重要的类 `InputMsg` 、 `Option`  和 `CallBackFunc` 。其他的一些枚举类型一些只有个别函数才会用到的结构体就不一一说明了，根据函数说明填入对应类型即可。

### 枚举输入消息

- `InputMsg` : 输入信息枚举类型，作为`void WOUOUI_MSG_QUE_SEND(InputMsg msg);` 的参数类型，用于给UI输入一个外界动作的消息，枚举的消息共有以下几种：

  ```C
  //---------输入消息枚举类型(标准的五向按键位样本)
  typedef enum {
      msg_up = 0x00,   // 上，或者last消息，表上一个
      msg_down,        // 下，或者next消息，表下一个
      msg_left,        // 左，混合模式时表示上一个
      msg_right,       // 右，混合模式时表示下一个
      msg_click,       // 点击消息，表确认，确认某一选项，回调用一次回调
      msg_return,      // 返回消息，表示返回，从一个页面退出
      msg_home,        // home消息，表回主界面(尚未设计，目前还没有设计对应的功能，默认以page_id为0的页面为主页面)
      msg_none = 0xFF, // none表示没有操作
  } InputMsg;          // 输入消息类型，
  ```

### 选项类

- `Option` ：选项类，其结构体成员如下：

  ```c
  //-------页面成员类型
  typedef struct Option {
      String text;
      // 这个列表项显示的字符串,
      // 无效果(-)/数值显示(=)/
      // 弹窗类:滑动数值弹窗(~)/微调数字弹窗($)/提示弹窗(!)/二值确认弹窗(#)/侧边列表(>)
      // 列表内:二值选框(@)
      // 跳转:跳转页面(+)/跳转波形页面($)/跳转文本页面({)
      String content;        // 文本内容
      int32_t val;           // 这个列表项关联的显示的值(可以用于设置初值) 
      uint8_t order;         // 该选项在列表/磁贴中的排序(0-255)
      DecimalNum decimalNum; // 小数位数
  } Option; // 通用选项类型
  ```

  >Option变量的初始化需要注意：
  >
  >**注意这个字符串前两个字符作为列表中行尾显示的判断，个人比较喜欢叻叻菌提供的习惯(如上注释所示)，具体什么字符开头对应列表行尾显示Option的什么成员可以在Conf文件中自己设定**，如下所示。
  >
  >```C
  >//以下四个字符串不能有重复，重复会按单选框显示，
  >//个人习惯是'-'一般选项；'~'数值弹窗；'='数值显示;'>'列表弹窗；'@'二值选项；'#'确认弹窗；'$'Spin弹窗
  >#define DEFAULT_LIST_LINETAIL_VAL_PREFIX    "~"       //listtext中使用这些字符其中一个，行尾会把val显示出来
  >#define DEFAULT_LIST_LINETAIL_TXT_PREFIX    "><"        //listtext中使用这些字符其中一个，行尾会把content显示出来
  >#define DEFAULT_LIST_LINETAIL_SPIN_PREFIX   "%$="        //listtext中使用这些字符其中一个，行尾会把val按照decimal显示为定点数
  >#define DEFAULT_LIST_LINETAIL_CONF_PREFIX   "@#"        //listtext中使用这些字符其中一个，行尾会显示一个单选框(其中第一个作为二值选项框会自动处理,如果开启自动处理的话)
  >```

### 回调函数

- `CallBackFunc` : 回调函数类型，每个页面都需要一个回调函数(如果没有回调函数，在对应初始化函数中置NULL即可)。

  通常需要定义一个形如`bool MainPage_CallBack(const Page *cur_page_addr, InputMsg msg) `的函数(其中，MainPage_CallBack是由我们定义的回调函数名(地址))，并该函数地址作为参数给对应的页面初始化函数。

  > **在页面中有msg输入时，就会调用该页面的回调函数**
  >
  > 传入回调函数的参数`self_page` 为当前页面的地址(以Page*指针的形式传入，可以强转为任何页面类型)；
  >
  > 传入回调函数的参数`msg`为当前页面输入的msg。

  需要注意的是每个页面都有成员`Page.auto_deal_with_msg`，用于控制页面是否会自动处理Msg，默认是使能的，页面会根据输入的Msg自动进行UI的操作，像切换选项等。

  ```c
  /**
   * @brief 设置页面是否自动处理消息
   * @param page 目标页面结构体指针
   * @param open true开启自动处理,false关闭自动处理
   */
  void WouoUI_SetPageAutoDealWithMsg(Page* page, bool open);
  ```

  如果使用上面这个接口函数失能自动处理的话，用户在回调函数中，除了要处理数据之外，还需要调用对应页面的接口函数，控制UI的动作(就是提供了一个更灵活的接口)。

下面会分成8个基础页面类型来介绍对应的页面类型，同时说明接口函数的使用(其实，大部分接口函数直接看注释都能明白的🤣)。

## UI通用的接口函数和参数

### 常用的UI接口函数：

```c
/**
 * @brief 发送消息到消息队列
 * @param msg 要发送的消息
 */
#define WOUOUI_MSG_QUE_SEND(msg) WouoUI_MsgQueSend(&(p_cur_ui->msg_queue), msg)
/**
 * @brief 选择默认UI
 */
void WouoUI_SelectDefaultUI(void);
/**
 * @brief 设置当前UI
 * @param ui 要设置的UI指针
 */
void WouoUI_SetCurrentUI(WouoUI *ui);
/**
 * @brief 附加发送缓冲区函数
 * @param fun 发送缓冲区的函数指针
 */
void WouoUI_AttachSendBuffFun(FunSendScreenBuff fun);
/**
 * @brief 处理UI逻辑
 * @param time 时间参数
 */
void WouoUI_Proc(uint16_t time);
/**
 * @brief 跳转到指定页面
 * @param self_page 当前页面地址
 * @param terminate_page 目标页面地址
 */
void WouoUI_JumpToPage(PageAddr self_page, PageAddr terminate_page);
/**
 * @brief 获取当前页面
 * @return 当前页面指针
 */
Page *WouoUI_GetCurrentPage(void);
```

没有通过`WouoUI_SetCurrentUI` 改变通常操作的UI对象的话，默认就是使用内置的ui对象(WouiUI.c内的全局变量)`default_ui` ，目前多UI对象只是留下了接口，相关代码还没有完善(因为一般也不会用到多个UI对象😂)。

### WouoUI的参数

UI的参数，默认UI参数使用内置的默认UI参数对象(WouoUI.c内的全局变量`g_default_ui_para`)，内容如下：

```c
//===================================全局变量==================================
// 全局UI参数集合对象(同时初始化)，这个UI的相关参数都在这个集合中定义
UiPara g_default_ui_para = {
    .ani_param = {
        [IND_ANI] = 120,  // 指示器动画速度
        [TILE_ANI] = 100, // 磁贴动画速度
        [TAG_ANI] = 100,  // 标签动画速度
        [LIST_ANI] = 100, // 列表动画速度
        [WAVE_ANI] = 100, // 波形动画速度
        [WIN_ANI] = 100,  // 弹窗动画速度
        [FADE_ANI] = 20,  // 页面渐变退出速度
    },
    .ufd_param = {
        [TILE_UFD] = false, // 磁贴图标从头展开开关
        [LIST_UFD] = false, // 菜单列表从头展开开关
    },
    .loop_param = {
        [TILE_LOOP] = true, // 磁贴图标循环模式开关
        [LIST_LOOP] = true, // 菜单列表循环模式开关
        [LIST_WIN_LOOP] = true, // 菜单弹窗循环模式开关
        },
    .slidestrstep_param ={
        [TILE_SSS] = 2,    // 磁贴字符串滚动步进
        [LIST_TEXT_SSS] = 1, // 列表文本滚动步进
        [LIST_VAL_SSS] = 1,  // 列表数值滚动步进
        [WAVE_TEXT_SSS] = 1, // 波形文本滚动步进
        [WAVE_VAL_SSS] = 1,  // 波形数值滚动步进 
        [WIN_TXT_SSS] = 1,   // 弹窗文本滚动步进
        [WIN_VAL_SSS] = 1,   // 弹窗数值滚动步进
    },
    .slidestrmode_param = {
        [TILE_SSS] = (SlideStrMode)2,      // 磁贴字符串滚动模式
        [LIST_TEXT_SSS] = (SlideStrMode)2,  // 列表文本滚动模式
        [LIST_VAL_SSS] = (SlideStrMode)2,   // 列表数值滚动模式
        [WAVE_TEXT_SSS] = (SlideStrMode)2,  // 波形文本滚动模式
        [WAVE_VAL_SSS] = (SlideStrMode)2,   // 波形数值滚动模式
        [WIN_TXT_SSS] = (SlideStrMode)2,    // 弹窗文本滚动模式
        [WIN_VAL_SSS] = (SlideStrMode)2,    // 弹窗数值滚动模式
    },
    .winbgblur_param = {
        [MGS_WBB] = (BLUR_DEGREE)2,    // 消息弹窗背景模糊程度
        [CONF_WBB] = (BLUR_DEGREE)2,   // 确认弹窗背景模糊程度
        [VAL_WBB] = (BLUR_DEGREE)2,    // 数值弹窗背景模糊程度
        [SPIN_WBB] = (BLUR_DEGREE)2,   // 微调弹窗背景模糊程度
        [LIST_WBB] = (BLUR_DEGREE)0,   // 列表弹窗背景模糊程度
    },
};
```

其中的滚动模式和模糊程度参数如下所示：(也可以自己多玩玩WouoUI_user.c提供的例子调整Setting页面下的选项就懂了😉)

```C
typedef enum
{
    SSM_HEAD_RESTART = 0x00, //到头后重新开始
    SSM_TIAL_RESTART,        //到尾后重新开始
    SSM_TAIL_STOP,           //到尾后停止
    SSM_STOP,                //完全停止不滚动的模式
}SlideStrMode;
typedef enum {
    BLUR_0_4 = 0x00, //完全显示
    BLUR_1_4,
    BLUR_2_4,
    BLUR_3_4,
    BLUR_4_4, //完全虚化
} BLUR_DEGREE;
```