cmake_minimum_required(VERSION 3.5)
find_package(PkgConfig)

set(PROJECT_NAME "oscillator-disciplining")

set(BUILD_DOC off)

# the version is the vX.Y.Z tag: packaging passes it as PACKAGE_VERSION, a checkout asks git
if(NOT PACKAGE_VERSION)
    execute_process(COMMAND git describe --tags --abbrev=0 --match "v[0-9]*"
        WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        OUTPUT_VARIABLE PACKAGE_VERSION OUTPUT_STRIP_TRAILING_WHITESPACE)
endif()
string(REGEX REPLACE "^v" "" PACKAGE_VERSION "${PACKAGE_VERSION}")
if(NOT PACKAGE_VERSION MATCHES "^[0-9]+\\.[0-9]+\\.[0-9]+$")
    message(FATAL_ERROR "No version: pass -DPACKAGE_VERSION=X.Y.Z or build from a checkout with a vX.Y.Z tag, got '${PACKAGE_VERSION}'")
endif()
message("${PROJECT_NAME} version is ${PACKAGE_VERSION}")
STRING(REGEX REPLACE "^([0-9]+)\\.[0-9]+\\.[0-9]+" "\\1" VERSION_MAJOR "${PACKAGE_VERSION}")
STRING(REGEX REPLACE "^[0-9]+\\.([0-9])+\\.[0-9]+" "\\1" VERSION_MINOR "${PACKAGE_VERSION}")
STRING(REGEX REPLACE "^[0-9]+\\.[0-9]+\\.([0-9]+)" "\\1" VERSION_PATCH "${PACKAGE_VERSION}")
set(PACKAGE_NAME "lib${PROJECT_NAME}")
set(PACKAGE_DESCRIPTION_SUMMARY "Minipod oscillator disciplining library.")

project(${PROJECT_NAME} C)

include(GNUInstallDirs)

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include/)

add_definitions("
    -O3
    -Wall
    -Wextra
    -Wformat=2
    -Wunused-variable
    -Wold-style-definition
    -Wstrict-prototypes
    -Wno-unused-parameter
    -Wmissing-declarations
    -Wmissing-prototypes
    -Wpointer-arith
    -DLOG_USE_COLOR")
add_definitions("-DPACKAGE_VERSION=\"${PACKAGE_VERSION}\"")

add_subdirectory(include)
add_subdirectory(pkgconfig)
add_subdirectory(src)
add_subdirectory(test)
