# Best Practices

<!-- md-trans-meta sourceCommit=3f01d8e820af1688ec2815162896b9b3440156af translatedAt=2026-12-17T08:58:34.403Z pushedAt=2026-12-18T11:07:09.483Z -->

This document describes how to adapt KDNN to TensorFlow, oneDNN, and ONNX Runtime.

## Adapting TensorFlow

This section describes how to adapt the matrix operators in TensorFlow (MatMul and FusedMatMul, which correspond to the Gemm operator of KDNN) for KDNN. Follow the instructions in this section. Improper operations may introduce undefined behavior. Exercise caution when performing this operation.

1. Install the base software.

    ```bash
    yum install gcc g++ zip python vim tar wget unzip 
    ```

2. Install Bazel by following the instructions in [Installing Bazel](https://www.hikunpeng.com/document/detail/en/SRA/ecosystemEnable/TensorFlow/kunpengtensorflow_02_0008.html) in the *TensorFlow Porting Guide*. Bazel is required for TensorFlow compilation. For TensorFlow 2.15.0, download Bazel 6.5.0.
3. Download open-source TensorFlow 2.15.0 from GitHub.

    ```bash
    git clone -b v2.15.0 https://github.com/tensorflow/tensorflow.git 
    ```

4. Download the optimization patch from GitCode and apply it to the open-source TensorFlow directory.

    ```bash
    git clone -b v2.15.0-2512 https://gitcode.com/boostkit/tensorflow.git sra-tensorflow 
    cp /path/to/sra-tensorflow/0001-boostsra-tensorflow.patch /path/to/tensorflow/ 
    cd /path/to/tensorflow && patch -p1 < 0001-boostsra-tensorflow.patch
    ```

5. Install the dependency components.

    ```bash
    yum install patchelf perl python3-devel
    pip3 install numpy==1.24.3
    pip3 install certifi==2023.7.22
    pip3 install requests==2.31.0
    pip3 install grpcio==1.59.0
    pip3 install packaging
    pip3 install wheel
    export C_INCLUDE_PATH=/usr/include/python3.9:$C_INCLUDE_PATH
    export CPLUS_INCLUDE_PATH=/usr/include/python3.9:$CPLUS_INCLUDE_PATH
    ```

    In the preceding commands, `/usr/include/python3.9` is the directory where `Python.h` is stored. Replace it with the actual directory in the compilation environment.

6. Prepare the KDNN header files and static library.

    ```bash
    cd /path/to/tensorflow/third_party/KDNN
    cp -r /usr/local/kdnn/include .
    mkdir -p src && cp /usr/local/kdnn/lib/threadpool/libkdnn.a src
    ```

7. Go to the KDNN directory and apply the header file patch to solve the problem that TensorFlow does not support the exception mechanism.

    ```bash
    patch -p0 < tensorflow_kdnn_include_adapter.patch
    ```

8. Return to the TensorFlow root directory and configure the build. For details about how to configure the compilation options, see [Installation from Source Code](https://www.hikunpeng.com/document/detail/en/SRA/ecosystemEnable/TensorFlow/kunpengtensorflow_02_0009.html) in the *TensorFlow Porting Guide*.

    ```bash
    cd ../..
    ./configure
    ```

9. Start the build.

    ```bash
    export TF_PYTHON_VERSION=3.9
    bazel --output_user_root=../output build -c opt --define=enable_kdnn=true //tensorflow/tools/pip_package:build_pip_package
    ```

    `../output` indicates the specified build output directory.

10. Install the pip package.

    ```bash
    ./bazel-bin/tensorflow/tools/pip_package/build_pip_package ./output-kdnn
    pip3 install ./output-kdnn/tensorflow-2.15.0-cp39-cp39-linux_aarch64.whl
    ```

## Adapting oneDNN

This section describes how to adapt KDNN to oneDNN. Follow the instructions in this section. Improper operations may introduce undefined behavior. Exercise caution when performing this operation.

**Adaptation Procedure<a name="section39201312169"></a>**

1. Obtain the oneDNN adaptation code. Assume that `/path/to` is the directory where the source code is cloned.

    ```bash
    git clone -b v3.1.0 https://gitcode.com/openeuler/kail_dnn_adapter
    cd kail_dnn_adapter
    git submodule update --init --recursive
    cd oneDNN-open
    ulimit -n 262144
    patch -p1 < ../0001-kdnn-adapter.patch
    ```

2. Go to the `/path/to/kail_dnn_adapter` directory and compile oneDNN.

    - For Kunpeng 920 processors:

        ```bash
        cd /path/to/kail_dnn_adapter
        sh build.sh --use_static_kdnn=off
        ```

        The `--use_static_kdnn=on/off` option specifies whether to use the KDNN static library or dynamic library during compilation. The default value is `off`.

    - For the new Kunpeng 920 processor model (the following example is based on the BiSheng Compiler):

        ```bash
        cd /path/to/kail_dnn_adapter
        sh build.sh --compiler=clang
        ```

    Compilation product path:

    Path to `libdnnl.so`: `out/oneDNN-open/build/src/`

    Paths to the dependency libraries:

    - Path to .so files related to ACL: `out/ComputeLibrary-23.11/build/`
    - Path to .so files related to KAIL: `/usr/local/kdnn/lib/omp/libkdnn.so`

    Linking `libdnnl.so` alone can obtain all interface functions of oneDNN v3.4.0.

    >![note](public_sys-resources/icon-note.gif) **NOTE:**
    >In the compile command, `--compiler=clang` indicates that the BiSheng Compiler is used. By default, GCC is used.

**Verification After Adaptation<a name="section193111321616"></a>**

After the compilation is complete, run and verify whether the adaptation is successful using the test cases provided with the software.

1. Go to the `/path/to/kail_dnn_adapter/out/llt/scripts` directory.

    ```bash
    cd /path/to/kail_dnn_adapter/out/llt/scripts
    ```

2. Run the test cases.

    ```bash
    python run_daily_build.py --working_dir=../../oneDNN-open/build/tests/benchdnn
    ```

    If all test case execution results are **passed** and the information shown in the following figure is returned, the oneDNN adaptation is successful.

    ![Echo of test case execution results](figures/zh-cn_image_0000002549872587.png)

## Adapting ONNX Runtime

This section describes how to adapt the KdnnFuseAttention operator (corresponding to the MultiHead Attention operator of KDNN) in ONNX Runtime for KDNN. Follow the instructions in this section. Improper operations may introduce undefined behavior. Exercise caution when performing this operation.

1. Obtain the open-source code of ONNX Runtime 1.26.0. Assume that the installation path is `/path/to`.

   ```bash
   cd /path/to
   git clone --branch v1.26.0 https://github.com/microsoft/onnxruntime.git
   ```

2. Download the optimization patch and apply it to the open-source ONNX Runtime.

   ```bash
   git clone --branch master https://gitcode.com/boostkit/onnxruntime.git kp_onnxruntime
   cd onnxruntime
   git apply ../kp_onnxruntime/patches/001-boostsra-onnxruntime-1.0.0-graph-optimization.patch
   ```

3. Put the KDNN header files and static library into the generated ONNX Runtime source code.

   ```bash
   export ORT_PATH=/path/to/onnxruntime
   mkdir -p $ORT_PATH/onnxruntime/core/kdnn/out
   cp -r /usr/local/kdnn/include $ORT_PATH/onnxruntime/core/kdnn/out
   cp -r /usr/local/kdnn/lib $ORT_PATH/onnxruntime/core/kdnn/out
   ```

4. Compile and install ONNX Runtime.

   ```bash
   ./build.sh --config Release --build_shared_lib --parallel \
     --compile_no_warning_as_error --skip_submodule_sync \
     --allow_running_as_root --skip_tests --build_wheel \
     --cmake_extra_defines onnxruntime_USE_KDNN=ON onnxruntime_USE_SVE=ON \
     --cmake_extra_defines CMAKE_DISABLE_FIND_PACKAGE_Protobuf=ON \
     --cmake_extra_defines FETCHCONTENT_TRY_FIND_PACKAGE_MODE=NEVER
   ```

After the installation is complete, run the following Python script to verify whether KDNN is successfully adapted to ONNX Runtime.

```python
import onnxruntime as ort
 
print(ort.__version__) 
print(ort.get_available_providers())
```

The command output is as follows.

```output
1.26.0
['KDNNExecutionProvider', 'CPUExecutionProvider', 'AnncExecutionProvider']
```

## Change History

| Version | Date | Description |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | This is the first official release. |
