cmake_minimum_required(VERSION 3.10)
project(trailblazer VERSION 1.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_EXTENSIONS ON)
set(CMAKE_C_STANDARD_REQUIRED OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(NOT CMAKE_GENERATOR MATCHES "^Visual Studio")
	include(GNUInstallDirs)
	find_library(Math, m REQUIRED)
	link_libraries(m)

	if(NOT BASEDIR)
		set(BASEDIR ${CMAKE_INSTALL_FULL_DATADIR}/${PROJECT_NAME})
		message(STATUS "BASEDIR: ${BASEDIR}")
	endif()
endif()

add_compile_definitions(BASEDIR=\"${BASEDIR}/\")
include_directories($<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>)


###############################################################################
cmake_policy(SET CMP0072 NEW)
find_package(OpenGL REQUIRED)
find_package(Threads REQUIRED)
find_package(glfw3 REQUIRED)
find_package(SFML COMPONENTS System Audio REQUIRED)
find_package(PNG REQUIRED)
find_package(glm REQUIRED)

###############################################################################
# Define the include directory and source file list
file(GLOB_RECURSE ${PROJECT_NAME}_SOURCE "src/*.c*")

# Specify target
add_executable(${PROJECT_NAME} ${${PROJECT_NAME}_SOURCE})
target_link_libraries(${PROJECT_NAME} Threads::Threads OpenGL::GL OpenGL::GLU glfw SFML::Audio SFML::System PNG::PNG)

file(COPY ${CMAKE_SOURCE_DIR}/assets DESTINATION ${CMAKE_BINARY_DIR})
file(COPY ${CMAKE_SOURCE_DIR}/mapgen DESTINATION ${CMAKE_BINARY_DIR})
install(DIRECTORY ${CMAKE_BINARY_DIR}/assets DESTINATION ${BASEDIR})
install(DIRECTORY ${CMAKE_BINARY_DIR}/mapgen DESTINATION ${BASEDIR})
install(TARGETS ${PROJECT_NAME})
