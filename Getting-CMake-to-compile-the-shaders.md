
[Home](https://github.com/bbar2/V4_Shaders/wiki)

### Getting CMake to compile the shaders
The tutorial starts with a shell script to convert the shader.xxx files to xxx.spv.  Here is what I ended up doing to CMakelists.txt to get CMake to do it.
```sh
# this seems to do it all, but seems overly complex.
# -- add_custom_target: new target dependent on xxx.spv files
# -- add_dependencies: to associate my_shaders target with main ${VULCAN_PROJECT_NAME} target
# -- add_custom_command: OUTPUT variety to create xxx.spv file dependent on the shader.xxx files

add_custom_target(my_shaders ALL DEPENDS ${CMAKE_SOURCE_DIR}/shaders/frag.spv)
add_dependencies(${VULKAN_PROJECT_NAME} my_shaders)
add_custom_command(OUTPUT ${CMAKE_SOURCE_DIR}/shaders/frag.spv
        COMMAND ${VULKAN_SDK_PATH}/bin/glslc shader.frag -o frag.spv
        MAIN_DEPENDENCY ${CMAKE_SOURCE_DIR}/shaders/shader.frag
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/shaders
        COMMENT "Compiling shader.frag to frag.spv")
```
### Alternate CMake approach
```sh
# CMake function for simple compile of shader.xxx to xxx.spv
# this works well, but:
# -- doesn't force shader compile when shader.xxx source changes
# -- compiles all shaders every time project rebuilds.
function(compile_shader SHADER)
    add_custom_command( TARGET ${VULKAN_PROJECT_NAME} PRE_BUILD
            COMMAND ${VULKAN_SDK_PATH}/bin/glslc shader.${SHADER} -o ${SHADER}.spv
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/shaders
            COMMENT "Compiling shader.${SHADER} to ${SHADER}.spv")
endfunction()
```
Then, after the add_executable for the main target:
```sh
add_executable(${VULKAN_PROJECT_NAME} main.cpp)
compile_shader("vert")
compile_shader("frag")
```

[Home](https://github.com/bbar2/V4_Shaders/wiki)