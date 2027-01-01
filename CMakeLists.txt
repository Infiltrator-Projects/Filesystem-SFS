# SPDX-License-Identifier: GPL-3.0-or-later
cmake_minimum_required(VERSION 3.20)
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" FILESYSTEM_VERSION LIMIT_COUNT 1)
project(FilesystemSFS VERSION ${FILESYSTEM_VERSION} LANGUAGES C)
include(CTest)
include(FetchContent)
find_package(OpenSSL REQUIRED)
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(INFILTRATR_COMMON_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(INFILTRATR_COMMON_BUILD_SHARED OFF CACHE BOOL "" FORCE)
FetchContent_Declare(infiltratr_common
  GIT_REPOSITORY https://github.com/Infiltrator-Projects/Libraries.git
  GIT_TAG 2ae380271b60df3b68f12fec36ec495ef4c0abb9)
FetchContent_MakeAvailable(infiltratr_common)
set_property(DIRECTORY "${infiltratr_common_SOURCE_DIR}" PROPERTY EXCLUDE_FROM_ALL TRUE)
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/version.h"
  "#define LD_VERSION \"${PROJECT_VERSION}\"\n")

# Actual Common V2 SFS0 root/bitmap decoder and canonical core only.
# The host-service V1 worker is retained but not part of the installed ELF.
add_library(sfs-driver SHARED
  module/sfs_module.c module/sfs_reader.c
  native/filesystems/sfs/core/sfs_core.c)
set_target_properties(sfs-driver PROPERTIES
  PREFIX "" OUTPUT_NAME "SFS" SUFFIX ".so" C_VISIBILITY_PRESET hidden)
target_include_directories(sfs-driver PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/native/filesystems/sfs/core"
  "${infiltratr_common_SOURCE_DIR}/include")
target_compile_options(sfs-driver PRIVATE -Wall -Wextra -Wpedantic -Werror)
target_link_options(sfs-driver PRIVATE
  -Wl,-z,defs
  "-Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/module/v2-only.map")
# One standalone Common V2 ELF. Boot supplies a read-only host at run time.
target_sources(sfs-driver PRIVATE module/standalone.c)
set_source_files_properties(module/standalone.c PROPERTIES COMPILE_OPTIONS "-fno-lto")
set_target_properties(sfs-driver PROPERTIES NO_SONAME TRUE)
target_include_directories(sfs-driver PRIVATE "${infiltratr_common_SOURCE_DIR}/include")
target_compile_options(sfs-driver PRIVATE -ffunction-sections -fdata-sections -fvisibility=hidden
  -ffreestanding -fno-builtin -fno-stack-protector -fno-tree-loop-distribute-patterns -mno-red-zone -mgeneral-regs-only -fcf-protection=none -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0)
target_link_options(sfs-driver PRIVATE
  -ffreestanding -fno-builtin -fno-stack-protector -fno-tree-loop-distribute-patterns -mno-red-zone -mgeneral-regs-only -fcf-protection=none -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0
  -nostdlib -Wl,-Bsymbolic,-z,defs,-z,noexecstack,-z,relro,-z,now,-z,nopack-relative-relocs,-z,max-page-size=4096 -Wl,--gc-sections)
add_custom_command(TARGET sfs-driver POST_BUILD
  COMMAND bash "${CMAKE_CURRENT_SOURCE_DIR}/tests/check-single-driver.sh" "$<TARGET_FILE:sfs-driver>"
  VERBATIM)

if(BUILD_TESTING)
  add_library(sfs-historical-test-support SHARED
    native/sfs_native.c
    native/sfs_worker.c
    module/sfs_module.c module/sfs_reader.c
    compat/legacy_services.c
    native/filesystems/sfs/core/sfs_core.c
    fixtures/sfs_codec.c
    compat/fixture_bridge.c)
  set_source_files_properties(native/sfs_worker.c PROPERTIES
    COMPILE_DEFINITIONS "main=ifs_sfs_worker_main")
  target_include_directories(sfs-historical-test-support PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/native"
    "${CMAKE_CURRENT_SOURCE_DIR}/compat"
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/fixtures/include"
    "${CMAKE_CURRENT_BINARY_DIR}"
    "${CMAKE_CURRENT_SOURCE_DIR}/native/filesystems/sfs/core"
    "${infiltratr_common_SOURCE_DIR}/include")
  target_compile_definitions(sfs-historical-test-support PRIVATE
    _GNU_SOURCE _FILE_OFFSET_BITS=64)
  target_compile_options(sfs-historical-test-support PRIVATE
    -Wall -Wextra -Wpedantic -Werror)
  target_link_libraries(sfs-historical-test-support PRIVATE
    InfiltratrCommon::Common OpenSSL::Crypto)

  add_executable(sfs-native-format-test tests/test_format.c)
  target_link_libraries(sfs-native-format-test PRIVATE InfiltratrCommon::Common ${CMAKE_DL_LIBS})
  target_compile_options(sfs-native-format-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
  add_test(NAME sfs-native-format COMMAND sh "${CMAKE_CURRENT_SOURCE_DIR}/tests/format_media.sh"
    "$<TARGET_FILE:sfs-native-format-test>" "$<TARGET_FILE:sfs-driver>")
  add_executable(sfs-module-test
    tests/test_sfs_module.c
    native/filesystems/sfs/core/sfs_core.c)
  target_include_directories(sfs-module-test PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/native/filesystems/sfs/core"
    "${infiltratr_common_SOURCE_DIR}/include")
  target_compile_options(sfs-module-test PRIVATE -Wall -Wextra -Wpedantic -Werror)
  target_link_libraries(sfs-module-test PRIVATE
    sfs-driver InfiltratrCommon::Common ${CMAKE_DL_LIBS})
  add_test(NAME sfs-v2-multi-volume-probe-and-mount COMMAND sfs-module-test)
  add_test(NAME sfs-freestanding-real-namespace
    COMMAND sfs-module-test "$<TARGET_FILE:sfs-driver>")
  add_test(NAME sfs-freestanding-v2-elf
    COMMAND bash "${CMAKE_CURRENT_SOURCE_DIR}/tests/check_firmware_v2.sh"
      "$<TARGET_FILE:sfs-driver>" "$<TARGET_FILE:sfs-driver>")

  add_executable(sfs-canonical-core-link-test
    tests/test_canonical_core.c
    native/filesystems/sfs/core/sfs_core.c)
  target_include_directories(sfs-canonical-core-link-test PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/native/filesystems/sfs/core")
  target_compile_options(sfs-canonical-core-link-test PRIVATE
    -Wall -Wextra -Wpedantic -Werror)
  add_test(NAME sfs-canonical-core-link COMMAND sfs-canonical-core-link-test)
  add_test(NAME sfs-production-v2-only
    COMMAND bash "${CMAKE_CURRENT_SOURCE_DIR}/tests/check_v2_exports.sh"
      "$<TARGET_FILE:sfs-driver>")
endif()

install(TARGETS sfs-driver LIBRARY DESTINATION /System/Libraries/Filesystems)
install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/docs/SFS.pdf"
  DESTINATION /System/Resources/Manuals/Filesystems RENAME "SFS.pdf")
