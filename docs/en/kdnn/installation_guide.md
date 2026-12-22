# Installation Guide

<!-- md-trans-meta sourceCommit=9d81a8d46ee090c5c20f76399a1388fa8d852f65 translatedAt=2026-12-17T08:58:34.403Z pushedAt=2026-12-18T11:07:09.483Z -->

This document provides the KDNN installation guide, covering the complete steps of environment verification, dependency installation, software package acquisition, and installation verification. It is intended for users who need to install KDNN in a Kunpeng processor environment.

## Verified Environments

To use KDNN smoothly and securely, ensure that your environment is one of the verified environments.

**Table 1** Verified environments for KDNN<a id="verified-environments-for-kdnn"></a>

<a name="zh-cn_topic_0000001831167081_table2919mcpsimp"></a>

| Component | OS | CPU | Compiler | Build Tool | Python Interpreter |
| --- | --- | --- | --- | --- | --- |
| KDNN | openEuler 22.03 LTS SP3 | New Kunpeng 920 processor model | GCC 10.3.1 | CMake 3.22.0 | Python 3.9.21 |
| KDNN | openEuler 22.03 LTS SP4<br>Kernel version later than 5.10.0-228.0.0.127 | Kunpeng 950 processor | GCC 12.3.1/BiSheng 4.2.0 | CMake 3.22.0 | Python 3.9.21 |

>![note](public_sys-resources/icon-note.gif) **NOTE** 
>
>- KDNN supports the new Kunpeng 920 processor model and Kunpeng 950 processor. Using other processors may cause undefined results.
>- KDNN is a low-level primitive library whose computational workflow manages memory read/write and allocation operations. It does not provide or distribute an operating system (OS). Users are responsible for OS installation and its subsequent security. Users must harden the OS based on their specific application scenarios, which includes disabling or removing unnecessary applications.
>- To prevent buffer overflow attacks, you are advised to use the address space layout randomization (ASLR) technology to randomize the layout of linear areas such as the heap, stack, and shared library mapping to make it more difficult for attackers to predict target addresses and locate code. This technology can be applied to heaps, stacks, and memory mapping areas (mmap base addresses, shared libraries, and vDSO pages). Enabling method: **echo 2 > /proc/sys/kernel/randomize_va_space**

## Configuring a Network Proxy<a name="ZH-CN_TOPIC_0000002518232616"></a>

If you cannot directly access the Internet, configure a network proxy temporarily or permanently. A permanent network proxy may cause password leakage because all users in the environment can obtain the password. Therefore, you are advised to configure a temporary network proxy. You can also select the proxy mode that better suits your requirements.

**Method 1: Configuring a Temporary Network Proxy<a name="section1694205085318"></a>**

1. Configure environment variables.

    In the commands, fill in the user name, password, proxy IP address, and proxy port based on actual conditions.

    ```bash
    export http_proxy="http://_Username:Password_@_Proxy IP address:proxy port_"
    export https_proxy=$http_proxy
    ```

2. Confirm that the Internet connection is normal.

    Run the `curl` command to access any website. If the website information is displayed, the proxy is successfully configured and the Internet is connected.

**Method 2: Configuring a Permanent Network Proxy<a name="section49515065317"></a>**

1. Modify the profile.
    1. Open the `/etc/profile` file.

        ```bash
        vi /etc/profile
        ```

    2. Press **i** to enter the insert mode and add the following content to the `/etc/profile` file.

        In the commands, fill in the user name, password, proxy IP address, and proxy port based on actual conditions.

        ```bash
        export http_proxy="http://_Username:Password_@_Proxy IP address:proxy port_"
        export https_proxy=$http_proxy 
        export no_proxy=127.0.0.1,localhost,local,.local
        ```

    3. Press **Esc**, type `:wq!`, and press **Enter** to save the file and exit.
    4. Make the proxy take effect.

        ```bash
        source /etc/profile
        ```

2. Confirm that the Internet connection is normal.

    Run the `curl` command to access any website. If the website information is displayed, the proxy is successfully configured and the Internet is connected.

## Installing Environment Dependencies

Use Yum repositories to install the base software on which the system depends, including GCC/G++.

1. Install system dependencies.

    ```bash
    yum install make git gcc-c++ cmake
    ```

2. Install the compiler GCC 10.3.1, GCC 12.3.1, or BiSheng 4.2.0.

## Obtaining the Software Package

### Downloading the Software Package

Obtain the corresponding software digital certificate and software installation package from the [AtomGit release page](https://gitcode.com/boostkit/boostsra/releases). Decompress the ZIP file to obtain the RPM installation package.

**Table 1** KDNN software package list<a id="kdnn-software-package-list"></a>

<a name="zh-cn_topic_0000001784526702_table677mcpsimp"></a>

| Package | Package Name | Release Version |
| --- | --- | --- |
| KDNN software package (GCC) | BoostKit-boostcore-kdnn_3.3.0.zip | v1.5.0 |
| KDNN software package (BiSheng Compiler) | BoostKit-boostcore-kdnn.3.0.0_bisheng.zip<sup>a</sup> | v1.2.0 |

a: Before using the software package, read [Kunpeng BoostKit User License Agreement 2.0](https://www.hikunpeng.com/en/legal/developer/boostkit/software/protocol). If you choose to continue using it, you are deemed to have agreed to the terms and conditions of the agreement.

### Verifying Package Integrity

#### Overview

To check whether the package was damaged during transmission or storage because of network or device issues, verify its integrity after obtaining it. Only a package that passes the verification can be deployed.<br>
Compare the checksum recorded in the checksum file with the checksum manually calculated for the software package. If the values are identical, the file is complete. Otherwise, the file integrity has been compromised and the package must be obtained again.

#### Prerequisites

Prepare the following files before verifying package integrity:

- Software package: `BoostKit-boostcore-kdnn_xxx.zip`.
- Checksum file: A `.sha256` file with the same name.

#### Procedure

Perform the following steps to verify file integrity:

1. Calculate the SHA-256 checksum of the package. On Linux, run:

   ```bash
   sha256sum BoostKit-boostcore-kdnn_xxx.zip
   ```

   On Windows, run:

   ```cmd
   certutil -hashfile BoostKit-boostcore-kdnn_xxx.zip SHA256
   ```

   The checksum is displayed after the command execution finishes.
2. Compare the checksum calculated in step 1 with the SHA-256 value in the checksum file.<br>
   If the values match, the file is complete. If they do not match, the file integrity has been compromised and the package must be obtained again.

## Using KDNN

### Installing KDNN

This section describes how to install KDNN using an RPM package and verify the installation. If you use parameters supported by the RPM package management tool but not described in this document, undefined behavior may be introduced. Exercise caution when performing this operation.

**Installation Procedure<a name="section39201312169"></a>**

1. Obtain the KDNN package by following [Obtaining the Software Package](#obtaining-the-software-package), and decompress it to obtain the binary RPM package.
2. Install KDNN.

    ```bash
    rpm -ivh boostcore-kdnn-xxxx.aarch64.rpm
    ```

    After the installation is complete, the directories of the header files, static library, and dynamic library of the KDNN are `/usr/local/kdnn/include`, `/usr/local/kdnn/lib/threadpool`, and `/usr/local/kdnn/lib/omp`, respectively.

    The **_xxxx_** in the preceding command indicates the version number.

**Verification After Installation<a name="section193111321616"></a>**

**Verifying KDNN**

1. Run the `source` command or log in to the terminal again for the environment variable to take effect.

    ```bash
    source /etc/profile
    ```

2. Check whether the environment variable `LD_LIBRARY_PATH` contains the installation path `/usr/local/kdnn/lib/omp` of the KDNN dynamic library.

    ```bash
    env | grep LD_LIBRARY_PATH
    ```

    If the variable contains the installation path, the installation is successful.

    After the installation, the corresponding files are generated in the installation path (the default path is `/usr/local/kdnn`). The `include` folder contains the header files of the sublibrary, and the `lib` folder contains the static and dynamic library files of KDNN.

### Uninstalling KDNN

If KDNN is no longer needed, uninstall it. Using parameters supported by the RPM package manager but not documented in this guide may result in undefined behavior. Proceed with caution.

1. Run the `rpm -e` command to uninstall the RPM package.

    ```bash
    rpm -e boostcore-kdnn
    ```

2. Confirm that the installation directory `/usr/local/kdnn` is deleted.

## Change History

| Version | Date | Description |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | This is the first official release. |
