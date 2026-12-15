cmake_minimum_required(VERSION 3.30)
project(LangulusLogger
   VERSION         1.0.0
   DESCRIPTION     "Langulus logging library, using {fmt} library"
   HOMEPAGE_URL    https://langulus.com
)

# Check if this project is built as standalone, or a part of something else 
if (PROJECT_IS_TOP_LEVEL OR NOT LANGULUS)
   set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
   set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
   set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
   include(LangulusUtilities.cmake)
   fetch_langulus_module(Core GIT_TAG wip)
endif()

set(BUILD_SHARED_LIBS OFF)

if (LANGULUS_OPTION_UNICODE)
   # Configure and link simdutf library                                    
   set(SIMDUTF_TESTS      OFF)
   set(SIMDUTF_TOOLS      OFF)
   set(SIMDUTF_ICONV      OFF)
   set(SIMDUTF_FUZZERS    OFF)
   set(SIMDUTF_BENCHMARKS OFF)
   fetch_external_module(
      simdutf
      GIT_REPOSITORY https://github.com/simdutf/simdutf.git
      GIT_TAG        v9.2.1
      GIT_SHALLOW    TRUE
   )
   get_target_property(SIMDUTF_LIBRARY_TYPE simdutf TYPE)
   if(NOT SIMDUTF_LIBRARY_TYPE STREQUAL "STATIC_LIBRARY")
      message(FATAL_ERROR "[LANGULUS] simdutf must be static to bundle Logger")
   endif()
   langulus_enable_ipo(simdutf)
   list(APPEND LOGGER_LIBRARIES simdutf)
endif()

if (LANGULUS_OPTION_LOGGING)
   # Configure {fmt} library                                                   
   fetch_external_module(
      fmt
      GIT_REPOSITORY https://github.com/fmtlib/fmt.git
      GIT_TAG        12.1.0
      GIT_SHALLOW    TRUE
   )

   if (EMSCRIPTEN)
      # Ensures that {fmt} is built with /utf-8 and without FMT_OS
      list(APPEND LOGGER_DEFINITIONS FMT_HEADER_ONLY)
      list(APPEND LOGGER_LIBRARIES fmt-header-only)
   else()
      get_target_property(FMT_LIBRARY_TYPE fmt TYPE)
      if(NOT FMT_LIBRARY_TYPE STREQUAL "STATIC_LIBRARY")
         message(FATAL_ERROR "[LANGULUS] fmt must be static to bundle Logger")
      endif()
      langulus_enable_ipo(fmt)
      list(APPEND LOGGER_LIBRARIES fmt)
   endif()
endif()

add_langulus_component(LangulusLogger
   SOURCES source/Logger.cpp source/HTML.cpp source/TXT.cpp
   INCLUDE_DIRECTORIES include
   INTERFACES LangulusCore
   LIBRARIES ${LOGGER_LIBRARIES}
   DEFINITIONS ${LOGGER_DEFINITIONS}
)

if(LANGULUS_OPTION_TESTING)
   enable_testing()
   add_subdirectory(test)
endif()