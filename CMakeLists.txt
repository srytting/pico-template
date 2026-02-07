cmake_minimum_required(VERSION 3.30)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

# set(PICO_PLATFORM rp2350)
# set(PICO_BOARD pico2_w)
set(PICO_PLATFORM rp2040)
set(PICO_BOARD pico_w)

include (../sdk/pico_sdk_init.cmake)

project(DefaultProject)

# set(PICO_TOOLCHAIN_PATH "/opt/arm-none-eabi-16/")
# set(PICO_CLIB "newlib")

# set(ARCH_FLAGS "-mcpu=cortex-m33")

# set(CMAKE_C_FLAGS_INIT "${ARCH_FLAGS}")
# set(CMAKE_CXX_FLAGS_INIT "${ARCH_FLAGS} -fno-wchar")
# set(CMAKE_ASM_FLAGS_INIT "${ARCH_FLAGS}")

pico_sdk_init()

add_executable(DefaultProject src/main.cpp)

target_compile_definitions(DefaultProject PRIVATE
PICO_USE_SW_SPIN_LOCKS=0
PICO_SPINLOCK_ID_COUNT=32
PICO_RP2350=1
)

target_include_directories(DefaultProject PRIVATE
   include
)

target_link_libraries(DefaultProject PRIVATE
pico_stdlib
hardware_adc
pico_cyw43_arch_lwip_threadsafe_background #<- for wifi
)

pico_enable_stdio_usb(DefaultProject 1) # <- lets you send debug stuff back to /dev/ttyACM0
pico_enable_stdio_uart(DefaultProject 0)

# Create map/bin/hex/uf2 files
pico_add_extra_outputs(DefaultProject)

# Enable USB serial
pico_enable_stdio_usb(DefaultProject 1)
pico_enable_stdio_uart(DefaultProject 0)

# add_subdirectory(deps/projectA)
