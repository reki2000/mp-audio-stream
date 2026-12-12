# The Flutter tooling requires that developers have CMake 3.10 or later
# installed. You should not increase this version, as doing so will cause
# the plugin to fail to compile for some customers of the plugin.
cmake_minimum_required(VERSION 3.10)

project(mp_audio_stream_library VERSION 0.0.1 LANGUAGES CXX)

add_library(mp_audio_stream SHARED
  "mp_audio_stream.cc"
)

set_target_properties(mp_audio_stream PROPERTIES
  PUBLIC_HEADER mp_audio_stream.h
  OUTPUT_NAME "mp_audio_stream"
)

target_compile_definitions(mp_audio_stream PUBLIC DART_SHARED_LIB)

if (ANDROID)
  # Support Android 15 16k page size. NDK r28+ does this by default; with
  # older NDKs both flags are needed, or GNU_RELRO ends only 4k-aligned and
  # .data/.bss become read-only on 16k devices.
  # https://developer.android.com/guide/practices/page-sizes#compile-r27-lower
  target_link_options(mp_audio_stream PRIVATE
    "-Wl,-z,max-page-size=16384"
    "-Wl,-z,common-page-size=16384")
endif()
