# SPDX-License-Identifier: Apache-2.0

zephyr_include_directories(StdDriver/inc)
zephyr_include_directories(Devices/cm3031/Include)

zephyr_sources_ifdef(
  CONFIG_SOC_SERIES_CM303X
  Devices/cm3031/Source/system_cm3031.c
)

add_subdirectory(StdDriver)
