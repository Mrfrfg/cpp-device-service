# Multithreaded TCP Device Service
[![C++ CI](https://github.com/Mrfrfg/cpp-device-service/actions/workflows/ci.yml/badge.svg)](https://github.com/Mrfrfg/cpp-device-service/actions/workflows/ci.yml)

一个使用 C++17 和 Linux Socket 实现的多线程设备数据服务。

## 功能

- TCP 文本协议
- 多客户端并发连接
- 固定大小线程池
- 有界客户端任务队列
- 过载快速拒绝
- 共享设备数据同步
- SIGINT 优雅停止
- RAII 管理文件描述符
- 单元测试与网络集成测试

## 环境要求

- Linux
- GCC/G++ 13 或兼容版本
- CMake 3.16 或更高版本
- pthread

## 构建

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build

## 从 GitHub 恢复项目

可以从 GitHub 克隆项目并重新构建：

```bash
git clone \
    https://github.com/Mrfrfg/cpp-device-service.git \
    lesson07-from-github

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Debug

cmake --build build
ctest --test-dir build --output-on-failure


## Command examples

Start the server:

```bash
./build/device_server

##Set and read a device value:
./build/device_client \
    "SET sensor-01 21.5" \
    "GET sensor-01"

##Use a custom port:
./build/device_server 9100

./build/device_client \
    --port 9100 \
    "GET sensor-01"
    
##保存后检查：

```bash
git diff
git diff --check

