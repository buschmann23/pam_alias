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

find_program(XSLTPROC_EXE NAMES xsltproc REQUIRED)

set(DOCBOOK_MANPAGE_STYLESHEET "http://docbook.sourceforge.net/release/xsl/current/manpages/docbook.xsl" CACHE STRING "Path or URL to the manpages docbook stylesheet")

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

add_custom_target(manpage ALL
    SOURCES pam_alias.8.xml
)

add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/pam_alias.8
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    COMMAND ${XSLTPROC_EXE} -o ${CMAKE_CURRENT_BINARY_DIR}/pam_alias.8 --path . --xinclude --nonet ${DOCBOOK_MANPAGE_STYLESHEET} pam_alias.8.xml
    DEPENDS manpage
    MAIN_DEPENDENCY pam_alias.8.xml
)

install(FILES ${CMAKE_CURRENT_BINARY_DIR}/pam_alias.8 DESTINATION ${CMAKE_INSTALL_MANDIR}/man8)
