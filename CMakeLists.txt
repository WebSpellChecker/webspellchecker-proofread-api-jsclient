cmake_minimum_required(VERSION 3.5)
project(ApiJsClient NONE) # NONE - don't enable and search for a C++ compiler - works faster

# Add targets
add_custom_target( WebApi ) # target is excluded from usual build (ALL removed)

add_custom_command(
	TARGET WebApi
	PRE_BUILD
	COMMAND npm run build
	WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
)

# this line is required to build WebApi on INSTALL step invocation only (to avoid double building)
# execute_process() ignores a failed command, so check its result to stop the build when npm fails
install(CODE "
	execute_process(COMMAND \"${CMAKE_COMMAND}\" --build \"${CMAKE_CURRENT_BINARY_DIR}\" --target WebApi RESULT_VARIABLE BUILD_RESULT)
	if(NOT BUILD_RESULT EQUAL 0)
		message(FATAL_ERROR \"WebApi build failed: \${BUILD_RESULT}\")
	endif()
")
