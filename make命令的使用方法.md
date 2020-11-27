# 关于MinGW
[MinGW](http://www.mingw.org/) 是一组包含文件和端口库，其功能是允许控制台模式的程序使用微软的标准C运行时（C Runtime）库

[更多了解>>](https://zhuanlan.zhihu.com/p/76613134)

# 软件安装
## mac OS的安装方式
使用软件包的管理器（brew）进行安装，只需终端运行下列命令快速安装即可：
```bash
brew install make
```
若无权限，前边加上`sudo`.

### brew安装方法
终端执行下列命令：
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
## window的安装方式
_可以看上边的“更多了解”里边详细讲述了windows的安装方式_

也可以看[我的博客文章](https://www.cnblogs.com/padding1015/p/14050931.html)

### 1、官网下载软件：
https://osdn.net/projects/mingw/releases/

下载后一直下一步就行，不过记住你安装到了哪个盘中，最好先拷贝下安装路径，后期设置环境变量用。

### 2、安装流程
这里先安装基础包（Basic Setup），三步骤：

![三步骤截图](https://cdn.jsdelivr.net/gh/xingorg1/xingorg1Blog/2020-11-27/1606489622199-image2020-11-4_16-43-57.png)

1：全部mark link

2：Installation 点击后，选中 apply

3: 点击Apply Changes 在线下载安装包。下载了很长时间

### 3、配置环境变量
为了能在Git Bash命令行窗口下使用这些命令，要修改系统环境变量

```bash
Path=%SystemRoot%\sys.....
# 前边不动，后边追加上你MinGW安装的地址下的bin路径。比如我安装到了D盘，路径如下
D:\MinGW\bin
```

## 参考文章：

1. [window下使用make命令](https://blog.csdn.net/YahamaTarGe/article/details/89380164)  
1. [windows系统搭建make编译环境](https://blog.csdn.net/LinusZhao1018/article/details/82152960?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.channel_param&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.channel_param)


