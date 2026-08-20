cmake_minimum_required(VERSION 3.20)

project(pam_alias
    VERSION 0.0.1
    DESCRIPTION "Map user names using an arbitrary file"
    HOMEPAGE_URL https://github.com/corecode/pam_alias
    LANGUAGES C
)

if (POLICY CMP0043)
  cmake_policy(SET CMP0043 NEW)
endif()

find_package(PkgConfig REQUIRED)
pkg_search_module(PAM REQUIRED IMPORTED_TARGET pam)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

include(GNUInstallDirs)

add_library(pam_alias SHARED)

target_sources(pam_alias
    PRIVATE
        pam_alias.c
)

target_link_libraries(pam_alias
    PRIVATE
        PkgConfig::PAM
)

set_target_properties(pam_alias
    PROPERTIES
        PREFIX ""
)

install(TARGETS pam_alias DESTINATION ${CMAKE_INSTALL_LIBDIR}/security)
