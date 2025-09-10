#
# This is HYDJET 1.9.3 library 
#
# build version 1
#----------------------------------------------------------------------------
# Setup the project

cmake_minimum_required(VERSION 3.5 FATAL_ERROR)	 
project(hydjet VERSION 1.9.2 LANGUAGES C CXX Fortran)

if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
  set(CMAKE_INSTALL_PREFIX "${PROJECT_SOURCE_DIR}/../HYDJET" CACHE PATH "Path to default install dir" FORCE)
endif()			

set(LookOverProjectFolders ${PROJECT_SOURCE_DIR} ${PROJECT_SOURCE_DIR}/*/ ${PROJECT_SOURCE_DIR}/*/*/ ${PROJECT_SOURCE_DIR}/*/*/*/ ${PROJECT_SOURCE_DIR}/*/*/*/*/)
set(CMAKE_VERBOSE_MAKEFILE ON)

# use, i.e. don't skip the full RPATH for the build tree
SET(CMAKE_SKIP_BUILD_RPATH  FALSE)

# when building, don't use the install RPATH already
# (but later on when installing)
SET(CMAKE_BUILD_WITH_INSTALL_RPATH FALSE)

SET(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_PREFIX}/lib")

# add the automatically determined parts of the RPATH
# which point to directories outside the build tree to the install RPATH
SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

# the RPATH to be used when installing, but only if it's not a system directory
LIST(FIND CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES "${CMAKE_INSTALL_PREFIX}/lib" isSystemDir)
IF("${isSystemDir}" STREQUAL "-1")
   SET(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_PREFIX}/lib")
ENDIF("${isSystemDir}" STREQUAL "-1")

#----------------------------------------------------------------------------
# 
set(HEPMC_LIBRARIES "NOTFOUND")
set(HEPMC_INCLUDE_DIR "NOTFOUND")
set(HEPMC3_LIBRARIES "NOTFOUND")
set(HEPMC3_INCLUDE_DIR "NOTFOUND")
set(PYQUEN_LIBRARIES "NOTFOUND")
option(HyTest "Do build HYDJET test?" OFF)
option(ifHepMC "Use HepMC output" OFF)
option(PyquenFromSource "Use PYQUEN from tarball" OFF)
list(APPEND CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/modules_cmake_standalone)

#This module respects HFS, e.g. defines lib or lib64 when it is needed. 
include("GNUInstallDirs")
#### RPATH handling #####
#----------------------------------------------------------------------------

if(HyTest) #to build test
  if(ifHepMC)#

    find_package(ROOT REQUIRED COMPONENTS Core RIO Tree) #Hist Graf Gpad)
    if(NOT ROOTSYS)
      message( ERROR " * !!!ERROR!!! * ROOT are not provided. Package compilation is impossible" )
      message( FATAL_ERROR " * !!!ERROR!!! * Provide root via -DROOTSYS=${ROOTSYS}" )
    endif()

    find_package(HepMC3)
    if(HEPMC3_INCLUDE_DIR MATCHES "NOTFOUND")
      find_package(hepmc3)
    endif()

    set(ifHepMC3 ON)
    if(HEPMC3_INCLUDE_DIR MATCHES "NOTFOUND")#HepMC3
      find_package(HepMC)# If no HepMC3, trying to use HepMC2
      set(ifHepMC3 OFF)
      set(ifHepMC2 ON)
      if (HEPMC_INCLUDE_DIR MATCHES "NOTFOUND")#No HepMC
        message(FATAL_ERROR " * !!!ERROR!!! * NO HepMC found! You have to provide path to the file HepMC3Config.cmake using -DHepMC3_DIR=[PATH] ")  
      elseif(HEPMC_LIBRARIES MATCHES "NOTFOUND")
        message(FATAL_ERROR " * !!!ERROR!!! * Please use HepMC3 version 3.1.1 or higher (in case of HepMC3), or check the lirary")
      endif()#No HepMC
    elseif(HEPMC3_LIBRARIES MATCHES "NOTFOUND")#HepMC3 with no lib
      message(FATAL_ERROR " * !!!ERROR!!! * HemMC3 from ${HEPMC3_INCLUDE_DIR} was installed incorrectly, no library found")
    endif()#HepMC3
    if(ifHepMC2)
      message(STATUS " * HemMC2 * HepMC2 include in ${HEPMC_INCLUDE_DIR} libs in ${HEPMC_LIBRARIES}")
    elseif(ifHepMC3)
      message(STATUS " * HemMC3 * HepMC3 include in ${HEPMC3_INCLUDE_DIR} libs in ${HEPMC3_LIBRARIES}")
    endif()
  endif()#ifHepMC
  message( STATUS " * Hydjet 1.9 * ${PROJECT_NAME}_test will be cteated" )
endif()#to build test

#---Compilation and Link options---------------------------------------------
if(CMAKE_SYSTEM_NAME MATCHES Darwin) #apple OS
  set(CMAKE_SHARED_LIBRARY_CREATE_Fortran_FLAGS "${CMAKE_SHARED_LIBRARY_CREATE_Fortran_FLAGS} -flat_namespace -single_module -undefined dynamic_lookup")
endif(CMAKE_SYSTEM_NAME MATCHES Darwin)

set(CMAKE_CXX_FLAGS                "${CMAKE_CXX_FLAGS} -fPIC")
set(CMAKE_CXX_FLAGS_DEBUG          "-g3 -Wall")
set(CMAKE_CXX_FLAGS_MINSIZEREL     "-Os -DNDEBUG")
set(CMAKE_CXX_FLAGS_RELEASE        "-O2 -DNDEBUG")
set(CMAKE_CXX_FLAGS_RELWITHDEBINFO "-g3 -O2")

# fortran flags needed for some tests and examples
# FFLAGS depend on the compiler
get_filename_component (Fortran_COMPILER_NAME ${CMAKE_Fortran_COMPILER} NAME)
if ("${CMAKE_Fortran_FLAGS}" STREQUAL "" )
  if ((Fortran_COMPILER_NAME MATCHES "gfortran.*") OR (Fortran_COMPILER_NAME MATCHES "f95.*"))
     set(CMAKE_Fortran_FLAGS            "-cpp -ffixed-form -ffixed-line-length-none -fPIC")
  elseif (Fortran_COMPILER_NAME MATCHES "ifort.*")
     set(CMAKE_Fortran_FLAGS            "-fno-automatic -fno-backslash -extend-source 132")	
  endif()
 # message(STATUS "Fortran compiler : ${Fortran_COMPILER_NAME}")
elseif()

endif()

# setting linker flags
IF(${CMAKE_SYSTEM_NAME} MATCHES "Darwin") 
  SET(CMAKE_EXE_LINKER_FLAGS "-Wl,-dead_strip_dylibs")
  SET(CMAKE_SHARED_LINKER_FLAGS "-Wl,-dead_strip_dylibs") 
  SET(STATIC_LIBRARY_FLAGS "-Wl,-dead_strip_dylibs")
ELSEIF(${CMAKE_SYSTEM_NAME} MATCHES "Linux")
  SET(CMAKE_EXE_LINKER_FLAGS "-Wl,--as-needed -lgcov")
  SET(CMAKE_SHARED_LINKER_FLAGS "-Wl,--as-needed -lgcov -shared")
  SET(STATIC_LIBRARY_FLAGS "-Wl,--as-needed -lgcov")
ENDIF()

#----------------------------------------------------------------------------
include(CheckCXXCompilerFlag)
CHECK_CXX_COMPILER_FLAG("-std=c++11" COMPILER_SUPPORTS_CXX11)
CHECK_CXX_COMPILER_FLAG("-std=c++0x" COMPILER_SUPPORTS_CXX0X)
if(COMPILER_SUPPORTS_CXX11)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++1y")
elseif(COMPILER_SUPPORTS_CXX0X)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x")
elseif( (ifHepMC2) OR (ifHepMC3) )
  message(FATAL_ERROR "Error!!! The compiler ${CMAKE_CXX_COMPILER} has no C++11 support. Usage of HepMC is impossible!")
endif()

#----------------------------------------------------------------------------
# Note!!!
# We do not recommend using GLOB to collect a list of source files from your source 
# tree. If no CMakeLists.txt file changes when a source is added or removed then the 
# generated build system cannot know when to ask CMake to regenerate. 
# TODO: to replace GLOB
# Locate sources and headers for this project

find_package(PYQUEN)
if((PYQUEN_LIBRARIES MATCHES "NOTFOUND") OR PyquenFromSource)  
  if(PyquenFromSource OR (EXISTS ${PROJECT_SOURCE_DIR}/${PYQUEN_DIR}) )
    add_subdirectory(${PYQUEN_DIR})
    set(PYQUEN_LIBRARIES pyquen)
  else()
    message(FATAL_ERROR " * !!!ERROR!!! * PYQUEN library not found, please use -DPyquenFromSource option")
  endif()
elseif(HyTest)
  install(FILES ${PYQUEN_LIBRARIES} DESTINATION lib)
endif()
find_package(LHAPDF)

file(GLOB sources_Hydjet ${PROJECT_SOURCE_DIR}/src/*.f)

add_library(${PROJECT_NAME} SHARED ${sources_Hydjet})

if(LHAPDF_LIBRARIES MATCHES "NOTFOUND")
  target_link_libraries(${PROJECT_NAME} ${PYQUEN_LIBRARIES} )
else()
  target_link_libraries(${PROJECT_NAME} ${PYQUEN_LIBRARIES} ${LHAPDF_LIBRARIES})
endif()

if(HyTest)#HydjetTest
  if(ifHepMC3)
    add_executable(${PROJECT_NAME}_test ${PROJECT_SOURCE_DIR}/test/TestHepMC3)
    target_include_directories(${PROJECT_NAME}_test PRIVATE ${PROJECT_SOURCE_DIR}/test)
    target_include_directories(${PROJECT_NAME}_test PUBLIC ${ROOT_INCLUDE_DIRS} ${HEPMC3_INCLUDE_DIR})
    target_link_libraries(${PROJECT_NAME}_test ${ROOT_LIBRARIES} ${HEPMC3_LIBRARIES} ${PROJECT_NAME})
  elseif(ifHepMC2)
    add_executable(${PROJECT_NAME}_test ${PROJECT_SOURCE_DIR}/test/TestHepMC2)
    target_include_directories(${PROJECT_NAME}_test PRIVATE ${PROJECT_SOURCE_DIR}/test)
    target_link_libraries(${PROJECT_NAME}_test ${ROOT_LIBRARIES} ${HEPMC_LIBRARIES} ${PROJECT_NAME})
  else()
    file(GLOB sources_HyTest ${PROJECT_SOURCE_DIR}/test/*.f)
    add_executable(${PROJECT_NAME}_test ${sources_HyTest})
    target_link_libraries(${PROJECT_NAME}_test ${PROJECT_NAME})
  endif()
  target_compile_definitions(${PROJECT_NAME}_test PUBLIC -DverNumb=${PROJECT_VERSION})
  install(FILES ${PROJECT_SOURCE_DIR}/test/tunes/${TUNE} DESTINATION ${CMAKE_INSTALL_PREFIX} RENAME HyInput)
else()#HydjetTest
  #message(STATUS " * Hydjet * Creating the library...")
endif()#HydjetTest


#---Install build products---------------------------------------------------
install(TARGETS ${PROJECT_NAME} DESTINATION lib)

if(HyTest)
  install(TARGETS ${PROJECT_NAME}_test DESTINATION ${CMAKE_INSTALL_PREFIX})
endif()
