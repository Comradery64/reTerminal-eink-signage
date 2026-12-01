cmake_minimum_required(VERSION 3.16)

# Deployment-specific settings (broker host, NTP server, ...) live in sdkconfig.defaults.local,
# which is gitignored. Layer it on top of the committed defaults when it exists. Defaults are only
# read when sdkconfig is (re)generated: after editing the .local file, delete sdkconfig so the
# next build picks the change up. config.hpp refuses to compile a unit with no broker host or NTP
# server, so a stale sdkconfig fails the build instead of producing a unit that can never connect.
if(EXISTS "${CMAKE_CURRENT_LIST_DIR}/sdkconfig.defaults.local")
    set(SDKCONFIG_DEFAULTS "sdkconfig.defaults;sdkconfig.defaults.local")
endif()

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(meeting_display)
