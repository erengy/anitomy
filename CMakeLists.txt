cmake_minimum_required(VERSION 3.21)

project(anitomy
	VERSION 2.0.0
	DESCRIPTION "Anime video filename parser"
	HOMEPAGE_URL https://github.com/erengy/anitomy
	LANGUAGES CXX
)

add_subdirectory(include)

if (PROJECT_IS_TOP_LEVEL)
	set(CMAKE_CXX_STANDARD 23)
	set(CMAKE_CXX_STANDARD_REQUIRED ON)
	set(CMAKE_CXX_EXTENSIONS OFF)

	list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_LIST_DIR}/cmake)
	set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/bin)

	include(AnitomyConfig)

	add_subdirectory(src)
	add_subdirectory(test)

	enable_testing()
	add_test(NAME "Unit" COMMAND anitomy-tests)
	add_test(NAME "Data" COMMAND anitomy-tests --test-data WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/test)
endif()
