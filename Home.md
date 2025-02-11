## 写在前面

### 简介&致谢

- 这是一个灵感源自WouoUI的**纯C语言(C99标准)**，**无依赖库(只需要C的标准库)**，适用于**多种不同大小屏幕**，**极易部署的代码框架**，可以快速构建、开发一个丝滑、Q弹的单色屏UI。
- 本项目最新的源码使用基于EasyX的PC仿真(该仿真模拟器由[[叻叻菌](https://space.bilibili.com/86391945)](https://space.bilibili.com/86391945)移植实现的)实现，之后会适配本项目的最开始的硬件版本(Air001上)，目前Air001硬件版本工程中使用的还是0.10版本，**其余工程都是最新的1.0.0（Stm32的工程在移植中，很快就能更新了）。**
- 在此十分感谢WouoUI(Arduino单文件版本)作者开源WouoUI的源码🙏🙏(是本项目的灵感来源)，这是[[WouoUI的Github链接](https://github.com/RQNG/WouoUI)](https://github.com/RQNG/WouoUI )和[[作者的b站链接](https://space.bilibili.com/9182439)](https://space.bilibili.com/9182439)。
- 同时感谢[[叻叻菌](https://space.bilibili.com/86391945)](https://space.bilibili.com/86391945)移植实现的基于EasyX的PC仿真版本🙏🙏，并为本项目引入 指示器连贯动画，使用渐进整形的动画参数代替浮点运算的神来之笔(👍)等很多新的特性。

### 版本声明和视频演示链接

- 1.0.0版本基于EasyX在PC上仿真的演示效果(视频制作中)。
- Air001的TestUI(0.1.0版本)例子的[[b站的演示视频](https://www.bilibili.com/video/BV19K421r76m/?share_source=copy_web&vd_source=d55bdbc2322bca2e7e5f953886166b1e)](https://www.bilibili.com/video/BV19K421r76m/?share_source=copy_web&vd_source=d55bdbc2322bca2e7e5f953886166b1e)
- Air001的LittleClock例子(0.1.0版本)的b站演示视频: https://www.bilibili.com/video/BV1J6421g7H1/
- Stm32的TestUI例子(0.1.0版本)的b站演示视频:  https://www.bilibili.com/video/BV1mS421P7CZ/
- 具体版本更新的说明和未来更新的进度查看最底部的[[项目维护](https://github.com/Sheep118/WouoUI-PageVersion/wiki/_new#%E9%A1%B9%E7%9B%AE%E7%BB%B4%E6%8A%A4)](#项目维护)

### 最新版本的新特性（1.0.0）

1.  **适配多尺寸屏幕**，可以通过WouoUI_conf.h中的宽长的宏定义更改屏幕宽长，所有页面的元素都会自动居中
2.  **字体自适应**，同样在WouoUI_conf.h中的修改页面使用的字体，页面会自适应字体的宽高
3.  **长文本自动滚动**，长文本在选中时会自动滚动，同时滚动模式、速度和起始延时都有参数可以调整
4.  **基于anim、slide动画监视的软件动态刷新**，相比硬件buff对比动态刷新：

- 软件刷新：基于动画监视，静止时完全停止状态机，只会轮询msg输入，通用性不如硬件动态刷新。
- 硬件刷新：基于buff对比，通用性强，但需要多一个buff作为对比，同时静止时，内部buff的clear和重新写入一直在运行，只是没有将buff发送

5. 主状态机优化，将弹窗抽象为页面(弹窗状态机和页面状态机融合)，支**持任意页面的弹窗调用和弹窗自身的嵌套调用**
6. 修改了回调函数类型，回调函数会将该页面msg传入，方便使用者进行更灵活的开发，且所有页面回调函数调用机制统一——**只要有该页面有msg输入就会调用**.
7. 宏参数检查和LOG提示
