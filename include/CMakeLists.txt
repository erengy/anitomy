add_library(anitomy INTERFACE)

target_compile_features(anitomy INTERFACE cxx_std_23)

target_sources(anitomy PUBLIC
    FILE_SET HEADERS
        BASE_DIRS ${CMAKE_CURRENT_LIST_DIR}
        FILES anitomy.hpp
)
