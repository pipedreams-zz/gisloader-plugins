# gisloader-Add-on für Archicad 30. Aufbau nach dem DevKit-Beispiel Browser_Control:
# Palette mit eingebettetem Browser (Web-App), JavaScript-Brücke nach C++, Import als Morph-Elemente.
# Bauen: cmake -B build -G Xcode && cmake --build build --config Release
cmake_minimum_required (VERSION 3.19)

function (SetCompilerOptions target)
	# DevKit 30 (wie 29) verlangt C++20.
	target_compile_features (${target} PUBLIC cxx_std_20)
	target_compile_options (${target} PUBLIC "$<$<CONFIG:Debug>:-DDEBUG>")
	if (WIN32)
		target_compile_options (${target} PUBLIC /W3 /WX /wd4996 /wd4499 /Zc:wchar_t- /EHsc -D_CRT_SECURE_NO_WARNINGS)
	else ()
		target_compile_options (${target} PUBLIC -Wall -Werror -fvisibility=hidden
			-Wno-multichar
			-Wno-ctor-dtor-privacy
			-Wno-invalid-offsetof
			-Wno-ignored-qualifiers
			-Wno-reorder
			-Wno-overloaded-virtual
			-Wno-unused-parameter
			-Wno-missing-field-initializers
			-Wno-unknown-pragmas
			-Wno-missing-braces
			-Wno-unused-private-field
			-Wno-return-std-move
			-Wno-unused-value
			-Wno-switch
			-Wno-deprecated
			-Wno-non-c-typedef-for-linkage
			-Wno-uninitialized-const-reference
			-Wno-shorten-64-to-32)
	endif ()
endfunction ()

function (AddGSModuleIncludeFolder target folder)
	message (STATUS "AddGSModuleIncludeFolder ${folder}")
	target_include_directories (${target} PUBLIC "${folder}")
endfunction ()

function (AddGSModuleLinkLibrary target library)	
	if (WIN32)
		file (GLOB libs "${library}/Win/*.lib")
		foreach (lib ${libs})
			message (STATUS "AddGSModuleLinkLibrary ${lib}")
			target_link_libraries (${target} ${lib})
		endforeach ()
	else ()
		message (STATUS "AddGSModuleLinkLibrary ${library}")
		target_link_libraries (${target} ${library})
	endif ()
endfunction ()


set_property (GLOBAL PROPERTY USE_FOLDERS ON)

get_filename_component (CMAKE_CURRENT_FOLDER_NAME "${CMAKE_CURRENT_LIST_DIR}" NAME)
set (CMAKE_SUPPRESS_REGENERATION 1)
set (CMAKE_CONFIGURATION_TYPES Debug;Release;RelWithDebInfo)
if (WIN32)
	# DevKit 30: GSRoot/Definitions.hpp verlangt VC++ 2022, Toolset v143.
	set (CMAKE_GENERATOR_TOOLSET v143)
	set (CMAKE_MSVC_RUNTIME_LIBRARY MultiThreadedDLL)
else ()
	# Archicad 30 braucht macOS 14.1 (LSMinimumSystemVersion der DevKit-Frameworks).
	set (CMAKE_OSX_DEPLOYMENT_TARGET 14.1)
	if (CMAKE_GENERATOR STREQUAL Xcode)
		set (CMAKE_OSX_ARCHITECTURES "$(ARCHS_STANDARD)" CACHE INTERNAL "" FORCE)
		set (CMAKE_XCODE_ATTRIBUTE_ONLY_ACTIVE_ARCH "NO")
	endif ()
endif ()
# Pfad zum Archicad API DevKit: -DAC_API_DEVKIT_DIR=… oder Umgebungsvariable AC_API_DEVKIT_DIR.
if (DEFINED ENV{AC_API_DEVKIT_DIR})
	set (AC_API_DEVKIT_DIR "$ENV{AC_API_DEVKIT_DIR}" CACHE PATH "API DevKit directory.")
else ()
	set (AC_API_DEVKIT_DIR "/Users/amp/Documents/coding/rdtx.ai/sdk/API.Development.Kit.MAC.30.3000" CACHE PATH "API DevKit directory.")
endif ()
# Buildnummer des DevKits (30.3000 → 3000); CompileResources.py braucht sie für ResConv.
set (AC_API_DEVKIT_BUILDNUM "3000" CACHE STRING "API DevKit build number.")
set (AC_ADDON_NAME "gisloader" CACHE STRING "Add-On name.")
set (AC_ADDON_LANGUAGE "INT" CACHE STRING "Add-On language code.")

message (STATUS "APIDevKit directory: ${AC_API_DEVKIT_DIR}")
set (ACAPINC_FILE_LOCATION ${AC_API_DEVKIT_DIR}/Support/Inc/ACAPinc.h)
if (EXISTS ${ACAPINC_FILE_LOCATION})
	file (READ ${ACAPINC_FILE_LOCATION} ACAPIncContent)
	string (REGEX MATCHALL "#define[ \t]+ServerMainVers_([0-9][0-9])" VersionList ${ACAPIncContent})
	set (ARCHICAD_VERSION ${CMAKE_MATCH_1})
	message (STATUS "Archicad Version: ${ARCHICAD_VERSION}")
	if (NOT ARCHICAD_VERSION EQUAL 30)
		message (FATAL_ERROR "gisloader wird für Archicad 30 gebaut, das DevKit ist für ${ARCHICAD_VERSION}.")
	endif ()
else ()
	message (FATAL_ERROR "Failed to detect Archicad version, please check the value of the AC_API_DEVKIT_DIR variable.")
endif ()

if (WIN32)
	add_definitions (-DUNICODE -D_UNICODE -D_ITERATOR_DEBUG_LEVEL=0 -DGS_WIN)
else ()
	add_definitions (-Dmacintosh=1 -DGS_MAC)
endif ()
add_definitions (-DACExtension)

project (${AC_ADDON_NAME})

set (AddOnSourcesFolder ./Src)
set (AddOnResourcesFolder .)

# AddOnResources

set (ResourceObjectsDir ${CMAKE_BINARY_DIR}/ResourceObjects)

file (GLOB AddOnImageFiles
	${AddOnResourcesFolder}/RFIX/Images/*.svg
)
if (WIN32)
	file (GLOB AddOnResourceFiles
		${AddOnResourcesFolder}/R${AC_ADDON_LANGUAGE}/*.grc
		${AddOnResourcesFolder}/RFIX/*.grc
		${AddOnResourcesFolder}/RFIX/*.grc
		${AddOnResourcesFolder}/RFIX.win/*.rc2
	)
else ()
	file (GLOB AddOnResourceFiles
		${AddOnResourcesFolder}/R${AC_ADDON_LANGUAGE}/*.grc
		${AddOnResourcesFolder}/RFIX/*.grc
		${AddOnResourcesFolder}/RFIX.mac/*.plist
	)
endif ()

source_group ("Images" FILES ${AddOnImageFiles})
source_group ("Resources" FILES ${AddOnResourceFiles})
add_custom_target (
	AddOnResources ALL
	DEPENDS "${ResourceObjectsDir}/AddOnResources.stamp"
	SOURCES ${AddOnResourceFiles} ${AddOnImageFiles}
)

get_filename_component (AddOnSourcesFolderAbsolute "${CMAKE_CURRENT_LIST_DIR}/${AddOnSourcesFolder}" ABSOLUTE)
get_filename_component (AddOnResourcesFolderAbsolute "${CMAKE_CURRENT_LIST_DIR}/${AddOnResourcesFolder}" ABSOLUTE)
# Seit DevKit 29 liegt der Ressourcen-Compiler nicht mehr unter Support/Tools, sondern bei
# den Beispielen (Tools/CompileResources.py samt JsonToGrcConverter). Er erwartet den
# Support-Ordner als DevKit-Pfad.
get_filename_component (APIDevKitToolsFolderAbsolute "${AC_API_DEVKIT_DIR}/Examples/Browser_Control/Tools" ABSOLUTE)
get_filename_component (APIDevKitSupportAbsolute "${AC_API_DEVKIT_DIR}/Support" ABSOLUTE)
if (NOT EXISTS "${APIDevKitToolsFolderAbsolute}/CompileResources.py")
	message (FATAL_ERROR "CompileResources.py fehlt unter ${APIDevKitToolsFolderAbsolute}.")
endif ()
find_package (Python3 3.10 REQUIRED COMPONENTS Interpreter)
set (CompileResourcesArgs "${AC_ADDON_NAME}" "${AC_ADDON_LANGUAGE}" "${AC_ADDON_LANGUAGE}" "${ARCHICAD_VERSION}" "${AC_API_DEVKIT_BUILDNUM}" "${APIDevKitSupportAbsolute}" "${AddOnSourcesFolderAbsolute}" "${AddOnResourcesFolderAbsolute}" "${ResourceObjectsDir}")
if (WIN32)
	add_custom_command (
		OUTPUT "${ResourceObjectsDir}/AddOnResources.stamp"
		DEPENDS ${AddOnResourceFiles} ${AddOnImageFiles}
		COMMENT "Compiling resources..."
		COMMAND ${CMAKE_COMMAND} -E make_directory "${ResourceObjectsDir}"
		COMMAND ${Python3_EXECUTABLE} "${APIDevKitToolsFolderAbsolute}/CompileResources.py" ${CompileResourcesArgs} "${ResourceObjectsDir}/${AC_ADDON_NAME}.res" --permissiveLocalization
		COMMAND ${CMAKE_COMMAND} -E touch "${ResourceObjectsDir}/AddOnResources.stamp"
	)
else ()
	add_custom_command (
		OUTPUT "${ResourceObjectsDir}/AddOnResources.stamp"
		DEPENDS ${AddOnResourceFiles} ${AddOnImageFiles}
		COMMENT "Compiling resources..."
		COMMAND ${CMAKE_COMMAND} -E make_directory "${ResourceObjectsDir}"
		COMMAND ${Python3_EXECUTABLE} "${APIDevKitToolsFolderAbsolute}/CompileResources.py" ${CompileResourcesArgs} "${CMAKE_BINARY_DIR}/$<CONFIG>/${AC_ADDON_NAME}.bundle/Contents/Resources" --permissiveLocalization
		COMMAND ${CMAKE_COMMAND} -E copy "${AC_API_DEVKIT_DIR}/Support/Inc/PkgInfo" "${CMAKE_BINARY_DIR}/$<CONFIG>/${AC_ADDON_NAME}.bundle/Contents/PkgInfo"
		# Symbol des Add-ons (CFBundleIconFile); der Ressourcen-Compiler des DevKits 30 kopiert es nicht mehr.
		COMMAND ${CMAKE_COMMAND} -E copy "${AC_API_DEVKIT_DIR}/Support/Inc/ArchiCADPlugin.icns" "${CMAKE_BINARY_DIR}/$<CONFIG>/${AC_ADDON_NAME}.bundle/Contents/Resources/ArchiCADPlugin.icns"
		COMMAND ${CMAKE_COMMAND} -E touch "${ResourceObjectsDir}/AddOnResources.stamp"
	)
endif ()

# AddOn

file (GLOB AddOnHeaderFiles
	${AddOnSourcesFolder}/*.h
	${AddOnSourcesFolder}/*.hpp
)
file (GLOB AddOnSourceFiles
	${AddOnSourcesFolder}/*.c
	${AddOnSourcesFolder}/*.cpp
)
file (GLOB AllCFiles
	${AddOnSourcesFolder}/*.c
)
set_source_files_properties(${AllCFiles} PROPERTIES LANGUAGE CXX)
set (
	AddOnFiles
	${AddOnHeaderFiles}
	${AddOnSourceFiles}
)
source_group ("Sources" FILES ${AddOnFiles})
if (WIN32)
	add_library (AddOn SHARED ${AddOnFiles})
else ()
	add_library (AddOn MODULE ${AddOnFiles})
endif ()

set_target_properties (AddOn PROPERTIES OUTPUT_NAME ${AC_ADDON_NAME})
if (WIN32)
	set_target_properties (AddOn PROPERTIES SUFFIX ".apx")
else ()
	set_target_properties (AddOn PROPERTIES BUNDLE TRUE)
	set_target_properties (AddOn PROPERTIES MACOSX_BUNDLE_INFO_PLIST "${CMAKE_CURRENT_LIST_DIR}/${AddOnResourcesFolder}/RFIX.mac/Info.plist")
	set_target_properties (AddOn PROPERTIES XCODE_ATTRIBUTE_PRODUCT_BUNDLE_IDENTIFIER "de.alexander-pfeiffer.gisloader")
	set_target_properties (AddOn PROPERTIES LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIG>")
endif ()

if (WIN32)
	target_link_options (AddOn PUBLIC "${ResourceObjectsDir}/${AC_ADDON_NAME}.res")
	target_link_options (AddOn PUBLIC /export:GetExportedFuncAddrs,@1 /export:SetImportedFuncAddrs,@2)
endif ()

target_include_directories (AddOn PUBLIC
	${AddOnSourcesFolder}
	${AC_API_DEVKIT_DIR}/Support/Inc
)

if (WIN32)
	target_link_libraries (AddOn
		"${AC_API_DEVKIT_DIR}/Support/Lib/ACAP_STAT.lib"
	)
else ()
	find_library (CocoaFramework Cocoa)
	target_link_libraries (AddOn
		"${AC_API_DEVKIT_DIR}/Support/Lib/libACAP_STAT.a"
		${CocoaFramework}
	)
endif ()

SetCompilerOptions (AddOn)
# GSRoot-Allokatoren durchgängig nutzen (wie GenerateAddOnProject im DevKit 30):
# GSNew.hpp und GSMalloc.hpp vor jeder Übersetzungseinheit einbinden.
get_filename_component (GSNewHpp "${AC_API_DEVKIT_DIR}/Support/Modules/GSRoot/GSNew.hpp" REALPATH)
get_filename_component (GSMallocHpp "${AC_API_DEVKIT_DIR}/Support/Modules/GSRoot/GSMalloc.hpp" REALPATH)
if (WIN32)
	target_compile_options (AddOn PRIVATE "SHELL:/FI \"${GSNewHpp}\"" "SHELL:/FI \"${GSMallocHpp}\"")
else ()
	target_compile_options (AddOn PRIVATE "SHELL:-include \"${GSNewHpp}\"" "SHELL:-include \"${GSMallocHpp}\"")
endif ()
# Testbuild: zusätzlicher JSON-Befehl gisloader.DebugExecuteJS (nie im ausgelieferten Bundle).
option (GISLOADER_DEBUG "Debug-Befehle einbauen" OFF)
if (GISLOADER_DEBUG)
	target_compile_definitions (AddOn PRIVATE GISLOADER_DEBUG=1)
endif ()
add_dependencies (AddOn AddOnResources)

get_filename_component (APIDevKitModulesDir "${AC_API_DEVKIT_DIR}/Support/Modules" ABSOLUTE)

file (GLOB GSIncludeFolders
	${APIDevKitModulesDir}/*
)
foreach (includeFolder ${GSIncludeFolders})
	AddGSModuleIncludeFolder (AddOn ${includeFolder})
endforeach ()

if (WIN32)
	set (APIDevKitLinkLibDir "${APIDevKitModulesDir}")
else ()
	get_filename_component (APIDevKitLinkLibDir "${AC_API_DEVKIT_DIR}/Support/Frameworks" ABSOLUTE)
endif ()

if (WIN32)
	file (GLOB GSLinkLibFolders ${APIDevKitLinkLibDir}/*)
else ()
	# Nur Frameworks und dylibs (DevKit 30 bringt etwa libXL.dylib mit; .DS_Store o. Ä. nicht linken).
	file (GLOB GSLinkLibFolders ${APIDevKitLinkLibDir}/*.framework ${APIDevKitLinkLibDir}/*.dylib)
endif ()
foreach (linkLibFolder ${GSLinkLibFolders})
	AddGSModuleLinkLibrary (AddOn ${linkLibFolder})
endforeach ()


