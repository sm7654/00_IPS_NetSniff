cmake_minimum_required(VERSION 4.0)
project(001_NetSniff C)

set(CMAKE_C_STANDARD 23)

add_executable(001_NetSniff main.c)

# Npcap SDK
target_include_directories(001_NetSniff PRIVATE
        "C:/Users/user/Downloads/npcap-sdk-1.17/Include"
)

target_link_directories(001_NetSniff PRIVATE
        "C:/Users/user/Downloads/npcap-sdk-1.17/Lib/x64"
)

target_link_libraries(001_NetSniff PRIVATE
        wpcap
        Packet
)