cmake_minimum_required(VERSION 3.10)
project(Testfile)

# qt6_srv: the sources are shared by Qt5 and Qt6
set(QT_MAJOR_VERSION 6)
add_subdirectory("../qt/src/winmsg_listener" "src/winmsg_listener")
