cmake_minimum_required(VERSION 3.22)
project(cg-consumer)

if(SELECTIVE_IMPORT)
    # Request only Top to exercise transitive imports without loading Unrelated.
    find_package(cg-library REQUIRED COMPONENTS Top OPTIONAL_COMPONENTS Missing)
    if(TARGET cg-library::unrelated OR cg-library_Missing_FOUND)
        message(FATAL_ERROR "The selective import included an unrequested or missing component")
    endif()
    if(NOT cg-library_Extra_FOUND OR NOT cg-library_Base_FOUND)
        message(FATAL_ERROR "The selective import omitted a transitive prerequisite")
    endif()
    # A second lookup must still be able to load a previously skipped component.
    find_package(cg-library REQUIRED COMPONENTS Unrelated)
else()
    find_package(cg-library REQUIRED)
endif()

if(NOT TARGET cg-library::unrelated)
    message(FATAL_ERROR "cg-library::unrelated target not found")
endif()

if(NOT TARGET cg-library::a)
    message(FATAL_ERROR "cg-library::a target not found")
endif()

if(NOT TARGET cg-library::b)
    message(FATAL_ERROR "cg-library::b target not found")
endif()

if(NOT TARGET cg-library::c)
    message(FATAL_ERROR "cg-library::c target not found")
endif()

if(NOT TARGET cg-library::d)
    message(FATAL_ERROR "cg-library::d target not found")
endif()

add_executable(cg-consumer main.cpp)
target_link_libraries(cg-consumer PRIVATE cg-library::top)
install(TARGETS cg-consumer RUNTIME DESTINATION bin LIBRARY DESTINATION lib ARCHIVE DESTINATION lib)
