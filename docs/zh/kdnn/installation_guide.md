# 安装指南

本文档介绍KDNN的安装指南，提供环境验证、依赖安装、软件包获取与安装验证的完整步骤，适用于需要在鲲鹏处理器环境中安装KDNN的用户。

## 已验证环境

为保证您可以顺利安全地使用KDNN，请确保所使用的环境信息在已验证环境范围内。

**表 1** KDNN已验证环境<a id="KDNN已验证环境"></a>

<a name="zh-cn_topic_0000001831167081_table2919mcpsimp"></a>

| 组件 | 操作系统 | CPU类型 | 编译器 | 构建工具 | Python解释器 |
| --- | --- | --- | --- | --- | --- |
| KDNN | openEuler 22.03 LTS SP3 | 鲲鹏920 7270Z/7280Z处理器 | GCC 10.3.1 | CMake 3.22.0 | Python 3.9.21 |
| KDNN | openEuler 22.03 LTS SP4<br>内核版本高于5.10.0-228.0.0.127 | 鲲鹏950 7592C处理器 | GCC 12.3.1/毕昇 4.2.0 | CMake 3.22.0 | Python 3.9.21 |

>![note](public_sys-resources/icon-note.gif) **说明：** 
>
>- KDNN目前支持鲲鹏920 7270Z/7280Z处理器、鲲鹏950 7592C处理器，使用其他处理器可能会造成未定义的结果。
>- KDNN为底层原语库，计算流程涉及内存读写、分配。KDNN不提供也不发布操作系统，操作系统须用户自行安装，不承担操作系统的安全责任，用户需要结合自身应用对操作系统安全加固，包括不安装或者移除不必要的应用等。
>- 为阻止缓冲区溢出攻击，建议使用ASLR（Address Space Layout Randomization）技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置。该技术可作用于堆、栈、内存映射区（mmap基址、shared libraries、vdso页）。开启方式：**echo 2 > /proc/sys/kernel/randomize_va_space**

## 配置网络代理<a name="ZH-CN_TOPIC_0000002518232616"></a>

如果环境无法直接访问外网，则需要配置网络代理。本章节提供临时配置和永久配置两种方法，永久配置网络代理有密码泄露的风险，环境中的所有用户均能获取配置的密码，因此推荐临时配置网络代理。您可以根据实际情况选择合理的配置方法。

**方法1：临时配置网络代理<a name="section1694205085318"></a>**

1. 配置环境变量。

    其中，用户名、密码、代理IP地址和代理端口请根据实际情况填写。

    ```bash
    export http_proxy="http://用户名:密码@代理IP地址:代理端口" 
    export https_proxy=$http_proxy
    ```

2. 确认可以访问外网。

    使用**curl**命令访问任意网站，若能显示网站信息则表示代理配置成功，可以访问外网。

**方法2：永久配置网络代理<a name="section49515065317"></a>**

1. 修改profile文件。
    1. 打开“/etc/profile“文件。

        ```bash
        vi /etc/profile
        ```

    2. 按“i“进入编辑模式，在“/etc/profile“文件中增加以下内容。

        其中，用户名、密码、代理IP地址和代理端口请根据实际情况填写。

        ```bash
        export http_proxy="http://用户名:密码@代理IP地址:代理端口" 
        export https_proxy=$http_proxy 
        export no_proxy=127.0.0.1,localhost,local,.local
        ```

    3. 按“Esc”键，输入“:wq!”，按“Enter”保存并退出编辑。
    4. 使代理生效。

        ```bash
        source /etc/profile
        ```

2. 确认可以访问外网。

    使用**curl**命令访问任意网站，若能显示网站信息则表示代理配置成功，可以访问外网。

## 安装环境依赖

本章节使用Yum源方式安装GCC/G++等系统依赖的基础软件。

1. 执行以下命令安装系统依赖。

    ```bash
    yum install make git gcc-c++ cmake
    ```

2. 安装编译器GCC 10.3.1或者GCC 12.3.1或者毕昇4.2.0。

## 获取软件包

### 软件包下载

从[AtomGit发布界面](https://gitcode.com/boostkit/boostsra/releases)获取对应的软件数字证书和软件安装包，用户解压zip文件后可获取RPM安装包。

**表 1** KDNN软件包获取列表<a id="KDNN软件包获取列表"></a>

<a name="zh-cn_topic_0000001784526702_table677mcpsimp"></a>

| 名称 | 包名 | 发布版本 |
| --- | --- | --- |
| KDNN软件包（GCC版本） | BoostKit-boostcore-kdnn_3.3.0.zip | v1.5.0 |
| KDNN软件包（毕昇编译器版本） | BoostKit-boostcore-kdnn.3.0.0_bisheng.zip<sup>a</sup> | v1.2.0 |

a：使用软件包前请先阅读[《鲲鹏应用使能套件BoostKit用户许可协议 2.0》](https://www.hikunpeng.com/zh/legal/developer/boostkit/software/protocol)，如确认继续使用，则默认同意协议的条款和条件。

### 软件包完整性校验

#### 简介

为了检查软件包在传输或存储过程中是否因网络或设备问题而不完整，在获取到软件包后，需要对软件包的完整性进行校验，通过了校验的软件包才能部署。<br>
这里通过对比校验文件中记录的校验值和手动方式计算的软件包校验值，判断软件包是否完整。若两个值相同，说明文件完整，否则，文件完整性被破坏，请重新获取软件包。

#### 前提条件

在校验软件包完整性之前，需要准备如下文件：

- 软件包：BoostKit-boostcore-kdnn_xxx.zip。
- 校验文件：同名的.sha256文件。

#### 操作指导

文件完整性校验操作步骤如下：

1. 计算软件包的sha256校验值。linux执行命令如下：

   ```bash
   sha256sum BoostKit-boostcore-kdnn_xxx.zip
   ```

   windows执行命令如下：

   ```cmd
   certutil -hashfile BoostKit-boostcore-kdnn_xxx.zip SHA256
   ```

   命令执行完成后，输出校验值。
2. 对比步骤1计算的校验值与校验文件中的SHA256值是否一致<br>
   如果校验值一致说明文件完整，如果校验值不一致则可以确认文件完整性已被破坏，需要重新获取。

## 如何使用KDNN

### 安装KDNN

本文提供RPM包安装KDNN的方法，请参照本节内容对KDNN进行安装和验证。若使用了RPM包管理工具支持但本文档中未说明的参数，可能会引入未定义行为，因此请谨慎操作。

**安装步骤<a name="section39201312169"></a>**

1. 按照[获取软件包](#获取软件包)获取到KDNN软件包，解压后得到二进制RPM包。
2. 安装KDNN。

    ```bash
    rpm -ivh boostcore-kdnn-xxxx.aarch64.rpm
    ```

    安装结束后，AI库的头文件和静态库、动态库文件目录分别为“/usr/local/kdnn/include“和“/usr/local/kdnn/lib/threadpool“、“/usr/local/kdnn/lib/omp“。

    上述命令中涉及的**_xxxx_**代表版本号。

**安装后验证<a name="section193111321616"></a>**

**验证KDNN**

1. 执行**source**命令或重新登录终端让环境变量生效。

    ```bash
    source /etc/profile
    ```

2. 查看环境变量LD\_LIBRARY\_PATH是否包含KDNN动态库的安装路径“/usr/local/kdnn/lib/omp“。

    ```bash
    env | grep LD_LIBRARY_PATH
    ```

    如果变量包含安装路径，说明安装成功。

    安装成功后在安装路径（默认路径是“/usr/local/kdnn“）下生成相应文件，其中，include文件夹包含子库的头文件，lib文件夹包含了KDNN库的静态库、动态库文件。

### 卸载KDNN

若不再需要使用KDNN，可卸载KDNN。若操作过程中使用了RPM包管理工具支持但本文档中未说明的参数，可能会引入未定义行为，请谨慎操作。

1. 执行**rpm -e**命令卸载RPM安装包。

    ```bash
    rpm -e boostcore-kdnn
    ```

2. 确认安装目录“/usr/local/kdnn“被删除。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
