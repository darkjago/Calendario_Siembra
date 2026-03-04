cmake_minimum_required(VERSION 3.16)

project(Calendario_Siembra VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON) # Procesa Q_OBJECT
set(CMAKE_AUTORCC ON) # Procesa archivos .qrc (recursos)
set(CMAKE_AUTOUIC ON) # (Opcional) Procesa archivos .ui

find_package(Qt6 REQUIRED COMPONENTS Core Gui Quick Qml)

qt_standard_project_setup(REQUIRES 6.8)

qt_add_executable(appCalendario_Siembra
    main.cpp
    Model.h
    ViewModel.h
    ViewModel.cpp
)

qt_add_qml_module(appCalendario_Siembra
    URI Calendario_Siembra
    VERSION 1.0
    QML_FILES Main.qml
    SOURCES ViewModel.h
    SOURCES ViewModel.cpp

)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
set_target_properties(appCalendario_Siembra PROPERTIES
#    MACOSX_BUNDLE_GUI_IDENTIFIER com.example.appCalendario_Siembra
    MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

target_link_libraries(appCalendario_Siembra
    PRIVATE Qt6::Quick Qt6::Core Qt6::Gui Qt6::Qml
)

include(GNUInstallDirs)
install(TARGETS appCalendario_Siembra
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
