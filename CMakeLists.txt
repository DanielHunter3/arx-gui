cmake_minimum_required(VERSION 3.19)
project(arx-gui LANGUAGES CXX VERSION 23)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets)

qt_standard_project_setup()

qt_add_executable(arx-gui
    WIN32 MACOSX_BUNDLE
    source/main.cpp
    source/mainwindow.cpp
    header/mainwindow.h
    forms/mainwindow.ui
)

target_include_directories(arx-gui PRIVATE header)

set_target_properties(arx-gui PROPERTIES
    AUTOUIC_SEARCH_PATHS "forms"
)

target_link_libraries(arx-gui
    PRIVATE
        Qt::Core
        Qt::Widgets
)

install(TARGETS arx-gui
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET arx-gui
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
