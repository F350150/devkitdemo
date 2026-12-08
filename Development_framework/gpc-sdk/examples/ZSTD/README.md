# **ZSTD demo**

简体中文 | [English](README_en.md)

## 介绍

1. [ZSTD](https://github.com/kunpengcompute/zstd)即ZSTD压缩库，是2016年开源的一款快速无损压缩算法，基于C语言开发，旨在提供zlib库对应级别的压缩解压速度和更高的压缩比。

## 编译依赖
1. 确保先编译 **ZSTD**;

[下载地址](https://github.com/kunpengcompute/zstd)
[编译参考](https://github.com/kunpengcompute/zstd)

2. 或者安装**kunpeng-gpc**和**kunpeng-gpc-devel** SDK

## 使用教程

1. 获取代码

   ```shell
   git clone https://github.com/kunpengcompute/devkitdemo.git
   ```

2. 切入到项目根路径

   ```shell
   cd ./devkitdemo/Development_framework/gpc-sdk/examples/ZSTD/
   ```

3. 编译demo

   ```shell
   mkdir build
   cd build
   cmake ..
   make
   ```

4. 运行demo

   文件名通过命令行参数传入，运行模式通过标准输入传入。模式值：1（压缩）、2（解压）、3（多文件压缩）、4（多文件解压）、5（多文件字典压缩）。

   ```shell
   # 压缩文件
   printf '1\n' | ./zstd_demo input.txt
   # 解压到内存
   printf '2\n' | ./zstd_demo input.txt.zst
   ```

5. 清理demo

   ```shell
   cd ..
   rm -rf build
   ```

