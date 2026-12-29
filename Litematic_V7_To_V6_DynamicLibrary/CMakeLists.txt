cmake_minimum_required(VERSION 3.15)
project(Litematic_V7_To_V6_DynamicLibrary LANGUAGES CXX)

add_library(Litematic_V7_To_V6_DynamicLibrary SHARED
    $<$<PLATFORM_ID:Windows>:platform/dllmain.cpp>
    JNI_Exports.cpp
    conversion_core/LitematicConversion.cpp
)

if(WIN32)
    set_target_properties(Litematic_V7_To_V6_DynamicLibrary PROPERTIES
        PREFIX ""
    )
endif()

set(RELEASE_VERSION_TAG "" CACHE STRING "Embedded tool version; empty omits the macro")
set(RELEASE_COMMIT_HASH "" CACHE STRING "Embedded commit hash; empty omits the macro")

if(NOT "${RELEASE_VERSION_TAG}" STREQUAL "")
    target_compile_definitions(Litematic_V7_To_V6_DynamicLibrary PRIVATE
        L7T6_TOOL_VERSION="${RELEASE_VERSION_TAG}"
    )
endif()

if(NOT "${RELEASE_COMMIT_HASH}" STREQUAL "")
    target_compile_definitions(Litematic_V7_To_V6_DynamicLibrary PRIVATE
        L7T6_TOOL_COMMIT_HASH="${RELEASE_COMMIT_HASH}"
    )
endif()

set_release_static_link(Litematic_V7_To_V6_DynamicLibrary)

if(WIN32)
    if(CMAKE_SYSTEM_PROCESSOR STREQUAL "AMD64" OR CMAKE_SYSTEM_PROCESSOR STREQUAL "x86_64")
        set(JNI_ARCH "x64")
    elseif(CMAKE_SYSTEM_PROCESSOR STREQUAL "ARM64" OR CMAKE_SYSTEM_PROCESSOR STREQUAL "aarch64")
        set(JNI_ARCH "ARM64")
    else()
        message(FATAL_ERROR "Unsupported Windows architecture: ${CMAKE_SYSTEM_PROCESSOR}")
    endif()

    set(JAVA_JVM_LIBRARY ${CMAKE_CURRENT_SOURCE_DIR}/jni/${JNI_ARCH}/lib/jvm.lib)
    set(JNI_INCLUDE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}/jni/${JNI_ARCH}/include)
elseif(UNIX)
    find_package(JNI REQUIRED)
endif()

target_include_directories(${PROJECT_NAME}
    PRIVATE
        ${JNI_INCLUDE_DIRS}
)

target_link_libraries(${PROJECT_NAME}
    PRIVATE
        ${JAVA_JVM_LIBRARY}
)

install(TARGETS Litematic_V7_To_V6_DynamicLibrary
    RUNTIME DESTINATION .
    LIBRARY DESTINATION .
    ARCHIVE DESTINATION .
)
