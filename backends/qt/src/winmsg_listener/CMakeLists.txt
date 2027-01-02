cmake_minimum_required(VERSION 3.10)

# Sources shared by the Qt5 and Qt6 servers: backends/qt5 and backends/qt6
# set QT_MAJOR_VERSION, then add this directory.
if(NOT QT_MAJOR_VERSION)
    message(FATAL_ERROR "QT_MAJOR_VERSION is not set: configure backends/qt5 or backends/qt6")
endif()

set(QT_SRV qt${QT_MAJOR_VERSION}_srv)
project(${QT_SRV} LANGUAGES CXX)

# Make Qt's moc run automatically for files with Q_OBJECT
set(CMAKE_AUTOMOC ON)

find_package(Qt${QT_MAJOR_VERSION} COMPONENTS
    Core
    Gui
    Widgets
    Quick
REQUIRED)

set(QT_SRV_PLATFORM_SOURCES)
if(WIN32)
    list(APPEND QT_SRV_PLATFORM_SOURCES dllmain.cpp)
else()
    list(APPEND QT_SRV_PLATFORM_SOURCES linux_entry.cpp)
endif()

add_library(${QT_SRV} SHARED
    ${QT_SRV_PLATFORM_SOURCES}
    pipe_server.h
    pipe_server.cpp
    qt_discovery_actions.h
    qt_discovery_actions.cpp
    qt_element_summary.h
    qt_element_summary.cpp
    qt_object_store.h
    qt_object_store.cpp
    qt_property_actions.h
    qt_property_actions.cpp
    qt_replies.h
    qt_replies.cpp
    qt_server.h
    qt_server.cpp
    qt_utils.h
    qt_utils.cpp
    qt_widget_actions.h
    qt_widget_actions.cpp
)

target_link_libraries(${QT_SRV} PRIVATE
    Qt${QT_MAJOR_VERSION}::Core
    Qt${QT_MAJOR_VERSION}::Gui
    Qt${QT_MAJOR_VERSION}::Widgets
    Qt${QT_MAJOR_VERSION}::Quick
)

if(MSVC)
    target_link_libraries(${QT_SRV} PRIVATE delayimp)
    target_link_options(${QT_SRV} PRIVATE "/DELAYLOAD:Qt${QT_MAJOR_VERSION}Quick.dll")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# stable DLL name
set_target_properties(${QT_SRV} PROPERTIES OUTPUT_NAME "${QT_SRV}" PREFIX "")
