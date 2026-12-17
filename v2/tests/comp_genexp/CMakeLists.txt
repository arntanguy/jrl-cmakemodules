add_cmake_test(NAME cg-library DEPENDS jrl-cmakemodules)
add_cmake_test(NAME cg-consumer DEPENDS cg-library BUILD_TARGET all)
add_cmake_test(
    NAME cg-consumer-selective
    SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/cg-consumer"
    DEPENDS cg-library
    BUILD_TARGET all
    EXTRA_OPTIONS -DSELECTIVE_IMPORT=ON
)
# Match the expected diagnostic so an unrelated configure failure does not pass.
foreach(failure IN ITEMS unknown cycle)
    if(failure STREQUAL "unknown")
        set(diagnostic "depends on unknown component")
    else()
        set(diagnostic "Cycle in export component dependencies")
    endif()
    add_cmake_test(
        NAME cg-library-${failure}
        SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/cg-library"
        DEPENDS jrl-cmakemodules
        EXTRA_OPTIONS "-DINVALID_COMPONENT_DEPENDENCY=${failure}"
        PASS_REGULAR_EXPRESSION "${diagnostic}"
    )
endforeach()
