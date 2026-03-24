# Light Thread Pool : An Industrial-Grade C++ Thread Pool

一个基于 Apache Arrow 核心组件改造的轻量级、高性能 C++ 线程池。

本项目将 Apache Arrow 内部久经考验的并发模块进行了剥离，移除了对 Arrow 庞大生态及 Bazel 构建工具的深度依赖，并将其重构为一个独立的、使用现代 CMake 管理的纯 C++ 组件。

## 🌟 核心特性 

工业级稳定性：核心调度逻辑源自 Apache Arrow，能够安全应对极高并发任务的调度与销毁。
现代 C++ 异步模型：使用 std::future 和 std::promise 替代了原有的自定义宏，完美支持异步任务的结果获取与异常捕获（如任务取消时的 std::future_error）。
轻量化重构：将 Bazel 构建环境手写重构为标准的 CMake 工程，支持一键静态库编译与单元测试集成。
 灵活的任务控制：支持动态扩缩容，支持 Stop Token 机制以优雅或强制取消排队中的任务。

## 🛠️ 快速构建 

本项目使用 CMake 构建，依赖 C++17 标准及系统的 Pthread 库。测试模块自带单头文件版 Catch2 框架。
```bash
# 1. 克隆项目
git clone [https://github.com/your-username/light-thread-pool.git](https://github.com/your-username/light-thread-pool.git)
cd light-thread-pool

# 2. 创建构建目录
mkdir build && cd build

# 3. 配置并编译 (多核并行编译)
cmake ..
make -j4


