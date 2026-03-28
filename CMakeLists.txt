# Copyright (c) 2020 ARM Limited. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.19.0 FATAL_ERROR)

set(MBED_PATH ${CMAKE_CURRENT_SOURCE_DIR}/mbed-os CACHE INTERNAL "")
set(MBED_CONFIG_PATH ${CMAKE_CURRENT_BINARY_DIR} CACHE INTERNAL "")
set(FREERTOS_PATH ${CMAKE_CURRENT_SOURCE_DIR}/vendor/FreeRTOS-Kernel CACHE INTERNAL "")
set(FREERTOS_PORT_PATH ${FREERTOS_PATH}/portable/GCC/ARM_CM4F CACHE INTERNAL "")
set(FREERTOS_CONFIG_PATH ${CMAKE_CURRENT_SOURCE_DIR}/freertos_config CACHE INTERNAL "")
set(APP_TARGET mbed-os-example-blinky)

include(${MBED_PATH}/tools/cmake/app.cmake)

add_subdirectory(${MBED_PATH})

add_executable(${APP_TARGET})

mbed_configure_app_target(${APP_TARGET})

project(${APP_TARGET})

if(NOT EXISTS ${FREERTOS_PATH}/tasks.c)
    message(FATAL_ERROR "FreeRTOS kernel not found under ${FREERTOS_PATH}. Clone it before configuring.")
endif()

set(FREERTOS_KERNEL_SRCS
    ${FREERTOS_PATH}/event_groups.c
    ${FREERTOS_PATH}/list.c
    ${FREERTOS_PATH}/queue.c
    ${FREERTOS_PATH}/stream_buffer.c
    ${FREERTOS_PATH}/tasks.c
    ${FREERTOS_PATH}/timers.c
    ${FREERTOS_PORT_PATH}/port.c
    ${FREERTOS_PATH}/portable/MemMang/heap4.c
)

add_library(freertos_kernel STATIC ${FREERTOS_KERNEL_SRCS})

target_include_directories(freertos_kernel
    PUBLIC
        ${FREERTOS_PATH}/include
        ${FREERTOS_PORT_PATH}
        ${FREERTOS_CONFIG_PATH}
)

target_sources(${APP_TARGET}
    PRIVATE
        main.cpp
)

target_link_libraries(${APP_TARGET}
    PRIVATE
        mbed-os
        freertos_kernel
)

mbed_set_post_build(${APP_TARGET})

option(VERBOSE_BUILD "Have a verbose build process")
if(VERBOSE_BUILD)
    set(CMAKE_VERBOSE_MAKEFILE ON)
endif()
