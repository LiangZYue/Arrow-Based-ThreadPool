# 1. 声明 CMake 最低版本和项目名称
cmake_minimum_required(VERSION 3.14)
project(light-thread-pool VERSION 1.0.0 LANGUAGES CXX)

# 2. 强制要求 C++17 标准 (Arrow 内部大量使用了现代 C++ 特性)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 3. 查找系统的多线程库 (必须的，因为底层肯定要依赖 pthread)
find_package(Threads REQUIRED)

# ==========================================
# 模块 A: 编译核心线程池库 (核心产物)
# ==========================================

# 搜集 src 目录下所有的 C++ 源文件 (自动获取 .cc 或 .cpp)
file(GLOB THREAD_POOL_SOURCES "src/*.cc" "src/*.cpp")

# 将源码编译为一个静态库
add_library(light_thread_pool STATIC ${THREAD_POOL_SOURCES})

# 设置头文件包含路径
# PUBLIC 意味着：不仅这个库自己编译时能找到 src 下的头文件，
# 后面链接了这个库的可执行文件（比如 test 和 example）也能自动找到！
target_include_directories(light_thread_pool PUBLIC 
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
)

# 链接系统的线程库
target_link_libraries(light_thread_pool PUBLIC Threads::Threads)

# ==========================================
# 模块 B: 编译 Examples (演示程序)
# ==========================================

# 搜集 examples 目录下的所有源文件，为每一个文件生成一个可执行程序
file(GLOB EXAMPLE_SOURCES "examples/*.cc" "examples/*.cpp")

foreach(EXAMPLE_SRC ${EXAMPLE_SOURCES})
    # 获取不带后缀的文件名 (例如 hello_world.cc 变成 hello_world)
    get_filename_component(EXAMPLE_NAME ${EXAMPLE_SRC} NAME_WE)
    
    # 定义可执行文件
    add_executable(example_${EXAMPLE_NAME} ${EXAMPLE_SRC})
    
    # 链接我们自己编译的线程池库
    target_link_libraries(example_${EXAMPLE_NAME} PRIVATE light_thread_pool)
endforeach()

# ==========================================
# 模块 C: 编译 Tests (测试程序) 
# ==========================================

enable_testing() # 开启 CTest 测试支持

# 测试文件在 tests 目录下
file(GLOB TEST_SOURCES "tests/*.cc" "tests/*.cpp")

foreach(TEST_SRC ${TEST_SOURCES})
    get_filename_component(TEST_NAME ${TEST_SRC} NAME_WE)
    add_executable(test_${TEST_NAME} ${TEST_SRC})
    
    # 【已修复】精准定位到 catch2 文件夹，解决 catch.hpp 找不到的问题
    target_include_directories(test_${TEST_NAME} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/third/catch2)
    
    target_link_libraries(test_${TEST_NAME} PRIVATE light_thread_pool)
    
    # 注册测试，这样你可以用 ctest 命令一键跑所有测试
    add_test(NAME ${TEST_NAME} COMMAND test_${TEST_NAME})
endforeach()
