
[Home](https://github.com/bbar2/V4_Shaders/wiki)

### Getting CMake to compile the shaders
The tutorial starts with a shell script to convert the shader.xxx files to xxx.spv.  Here is what I ended up doing to CMakelists.txt to get CMake to do it.
```sh
add_executable(${VULKAN_PROJECT_NAME} main.cpp)

# this seems to do it all, but seems overly complex.
# -- add_custom_command: OUTPUT variety to create xxx.spv file dependent on the shader.xxx files
# -- add_custom_target: new target dependent on xxx.spv files
# -- add_dependencies: to associate my_shaders target with main ${VULCAN_PROJECT_NAME} target
function(compile_shader NAME)
    # create a variable of all compiled shader file names, for add_custom_target
    set(SPV_FILES ${SPV_FILES} ${CMAKE_SOURCE_DIR}/shaders/${NAME}.spv PARENT_SCOPE)

    # Build a command to compile each xxx.spv from shader.xxx source
    add_custom_command(OUTPUT ${CMAKE_SOURCE_DIR}/shaders/${NAME}.spv
            COMMAND ${VULKAN_SDK_PATH}/bin/glslc shader.${NAME} -o ${NAME}.spv
            MAIN_DEPENDENCY shaders/shader.${NAME}
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/shaders
            COMMENT "Compiling shader.${NAME} to ${NAME}.spv")
endfunction()

# call these before add_custom_target, to build the SPV_FILES variable
compile_shader(vert)
compile_shader(frag)
add_custom_target(my_shaders DEPENDS ${SPV_FILES})
add_dependencies(${VULKAN_PROJECT_NAME} my_shaders)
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