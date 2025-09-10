#
# This is HYDJET2 2.4.4 library 
#
# build version 2
#----------------------------------------------------------------------------
# Setup the project

cmake_minimum_required(VERSION 3.5 FATAL_ERROR)	 
project(hydjet2 VERSION 2.4.4 LANGUAGES C CXX Fortran)

#This module respects HFS, e.g. defines lib or lib64 when it is needed. 
include("GNUInstallDirs")

message(STATUS "Install dirs: 
lib: ${CMAKE_INSTALL_FULL_LIBDIR} 
include: ${CMAKE_INSTALL_FULL_INCLUDEDIR} 
data: ${CMAKE_INSTALL_FULL_DATADIR} 
bin:  ${CMAKE_INSTALL_FULL_BINDIR}")

set(public_headers_install_perfix ${CMAKE_INSTALL_FULL_INCLUDEDIR})
set(library_install_perfix ${CMAKE_INSTALL_FULL_LIBDIR})
set(data_install_perfix ${CMAKE_INSTALL_FULL_DATADIR})
set(binary_install_perfix ${CMAKE_INSTALL_FULL_BINDIR})

set(data_files_Hydjet2 ${PROJECT_SOURCE_DIR}/data/particles.data
    ${PROJECT_SOURCE_DIR}/data/tabledecay.txt
    )

set(sources_Hydjet2 ${PROJECT_SOURCE_DIR}/src/DatabasePDG.cxx
    ${PROJECT_SOURCE_DIR}/src/DecayChannel.cxx
    ${PROJECT_SOURCE_DIR}/src/EquationSolver.cxx
    ${PROJECT_SOURCE_DIR}/src/GrandCanonical.cxx
    ${PROJECT_SOURCE_DIR}/src/HadronDecayer.cxx
    ${PROJECT_SOURCE_DIR}/src/HankelFunction.cxx
    ${PROJECT_SOURCE_DIR}/src/Hydjet2.cxx
    ${PROJECT_SOURCE_DIR}/src/InitialState.cxx
    ${PROJECT_SOURCE_DIR}/src/InitialStateHydjet.cxx
    ${PROJECT_SOURCE_DIR}/src/Particle.cxx
    ${PROJECT_SOURCE_DIR}/src/ParticlePDG.cxx
    ${PROJECT_SOURCE_DIR}/src/ParticleTable.cxx
    ${PROJECT_SOURCE_DIR}/src/progs_fortran.f
    ${PROJECT_SOURCE_DIR}/src/RandArrayFunction.cxx
    ${PROJECT_SOURCE_DIR}/src/StrangeDensity.cxx
    ${PROJECT_SOURCE_DIR}/src/StrangePotential.cxx
    ${PROJECT_SOURCE_DIR}/src/UKUtility.cxx
    )

set(public_headers_Hydjet2 ${PROJECT_SOURCE_DIR}/interface/Hydjet2.h
    ${PROJECT_SOURCE_DIR}/interface/InitialParams.h
    )
#if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
#  set(CMAKE_INSTALL_PREFIX "${PROJECT_SOURCE_DIR}/../HYDJET2" CACHE PATH "Path to default install dir" FORCE)
#endif()			

set(LookOverProjectFolders ${PROJECT_SOURCE_DIR} ${PROJECT_SOURCE_DIR}/*/ ${PROJECT_SOURCE_DIR}/*/*/ ${PROJECT_SOURCE_DIR}/*/*/*/ ${PROJECT_SOURCE_DIR}/*/*/*/*/)
set(CMAKE_VERBOSE_MAKEFILE ON)

#----------------------------------------------------------------------------
# 
set(HEPMC_LIBRARIES "NOTFOUND")
set(HEPMC_INCLUDE_DIR "NOTFOUND")
set(HEPMC3_LIBRARIES "NOTFOUND")
set(HEPMC3_INCLUDE_DIR "NOTFOUND")
set(PYQUEN_LIBRARIES "NOTFOUND")
set(PYQUEN_LIBRARY_DIR "NOTFOUND")

option(DoSysInstall "Do system installation?" OFF)
option(HyTest "Do build HYDJET test?" OFF)
option(ifHepMC "Use HepMC output" OFF)
option(PyquenFromSource "Use PYQUEN from tarball" OFF)
option(DEF "Preprocessor definitions")

#CMAKE_DEPENDENT_OPTION(USE_FOO "Use Foo" ON
#                       "NOT ifHepMC2;NOT ifHepMC3" OFF)
#list(APPEND CMAKE_MODULE_PATH /afs/cern.ch/sw/lcg/external/cmaketools/1.1/modules)
list(APPEND CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/modules_cmake_standalone)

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
if("${CMAKE_Fortran_FLAGS}" STREQUAL "" )
    if((Fortran_COMPILER_NAME MATCHES "gfortran.*") OR (Fortran_COMPILER_NAME MATCHES "f95.*"))
        set(CMAKE_Fortran_FLAGS            "-cpp -ffixed-form -ffixed-line-length-none -fPIC")
    elseif (Fortran_COMPILER_NAME MATCHES "ifort.*")
        set(CMAKE_Fortran_FLAGS            "-fno-automatic -fno-backslash -extend-source 132")	
    endif()
    message(STATUS "Fortran compiler : ${Fortran_COMPILER_NAME}")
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
#CHECK_CXX_COMPILER_FLAG("-std=c++0x" COMPILER_SUPPORTS_CXX0X)
CHECK_CXX_COMPILER_FLAG("-std=c++11" COMPILER_SUPPORTS_CXX11)
CHECK_CXX_COMPILER_FLAG("-std=c++14" COMPILER_SUPPORTS_CXX14)
CHECK_CXX_COMPILER_FLAG("-std=c++17" COMPILER_SUPPORTS_CXX17)
if(COMPILER_SUPPORTS_CXX11)
    #set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC -pthread -std=c++17 -m64 -I/usr/include/root")
#elseif(COMPILER_SUPPORTS_CXX0X)
#  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x")
else()
    message(FATAL_ERROR "Error!!! The compiler ${CMAKE_CXX_COMPILER} has no C++17 support.")
endif()

if(DEF)
    add_definitions(-D${DEF})
endif()

#----------------------------------------------------------------------------
# ROOT for Core
find_package(ROOT REQUIRED COMPONENTS Core RIO Tree) #Hist Graf Gpad)
if(NOT ROOTSYS)
    message( ERROR " * !!!ERROR!!! * ROOT are not provided. Package compilation is impossible" )
    message( FATAL_ERROR " * !!!ERROR!!! * Provide root via -DROOTSYS=${ROOTSYS}" )
endif()

execute_process(COMMAND root-config --cflags OUTPUT_VARIABLE root_cxx)
string(REPLACE "\n" "" root_cxx ${root_cxx})
string(REPLACE "\"" "" root_cxx ${root_cxx})

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${root_cxx}" )

if(HyTest) #to build test
    if(ifHepMC)#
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
            message(STATUS " * HepMC * HepMC include in ${HEPMC_INCLUDE_DIR} libs in ${HEPMC_LIBRARIES}")
        elseif(HEPMC3_LIBRARIES MATCHES "NOTFOUND")#HepMC3 with no lib
            message(FATAL_ERROR " * !!!ERROR!!! * HemMC3 from ${HEPMC3_INCLUDE_DIR} was installed incorrectly, no library found")
        else()
            message(STATUS " * HepMC * HepMC include in ${HEPMC3_INCLUDE_DIR} libs in ${HEPMC3_LIBRARIES}")
        endif()#Hepmc3
    endif()#ifHepMC
    message( STATUS " * Hydjet * TEST * ${PROJECT_NAME} will be cteated" )
endif()#to build test
message(STATUS "Hydjet2: Fortran FLAGS ${CMAKE_Fortran_FLAGS}")
message(STATUS "Hydjet2: CXX FLAGS ${CMAKE_CXX_FLAGS} ${CMAKE_CXX_FLAGS_${CMAKE_BUILD_TYPE}}  " )

message ("Starting cmake project ROOT: ${ROOTSYS} LIB: ROOT= ${ROOT_LIBRARIES} HepMC= ${HEPMC_LIBRARIES} HepMC3= ${HEPMC3_LIBRARIES} Pythia= ${PYTHIA6_LIBRARIES} CERNLIB= ${CERNLIB_LIBRARIES} LHAPDF= ${LHAPDF_LIBRARIES}")

find_package(PYQUEN)
#find_package(PYQUEN 1.5.4 EXACT MODULE)
if((PYQUEN_LIBRARIES MATCHES "NOTFOUND") OR PyquenFromSource)  
    set(LOCAL TRUE) 
    if(PyquenFromSource OR (EXISTS ${PROJECT_SOURCE_DIR}/${PYQUEN_DIR}) ) 
        add_subdirectory(${PYQUEN_DIR})
        set(PYQUEN_LIBRARIES pyquen)
    else()
        message(FATAL_ERROR " * !!!ERROR!!! * PYQUEN library not found, please use -DPyquenFromSource option")
    endif()
else()
    #install(FILES ${PYQUEN_LIBRARIES} DESTINATION lib)
endif()

find_package(LHAPDF)

add_library(${PROJECT_NAME} SHARED ${sources_Hydjet2})
set_target_properties(${PROJECT_NAME} PROPERTIES 
    VERSION ${PROJECT_VERSION}
    SOVERSION 2.4                                        
    PUBLIC_HEADER ${PROJECT_SOURCE_DIR}/interface/Hydjet2.h
    #DATA ${data_files_Hydjet2}
    )
if( (DEFINED LOCAL) OR ( "${library_install_perfix}" STREQUAL "${PYQUEN_LIBRARY_DIR}" ) OR ( "${PROJECT_SOURCE_DIR}/${PYQUEN_DIR}/lib" STREQUAL "${PYQUEN_LIBRARY_DIR}" ) ) 
    # the RPATH to be used when installing, but only if it's not a system directory
    LIST(FIND CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES "${library_install_perfix}" isSystemDir)
    IF("${isSystemDir}" STREQUAL "-1")
        SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
        set_target_properties(${PROJECT_NAME} PROPERTIES INSTALL_RPATH "$ORIGIN")
    ENDIF("${isSystemDir}" STREQUAL "-1")
endif()

target_include_directories(${PROJECT_NAME} PUBLIC ${PROJECT_SOURCE_DIR}/interface)
target_include_directories(${PROJECT_NAME} PUBLIC ${ROOT_INCLUDE_DIRS} )
#set_target_properties(${PROJECT_NAME} PROPERTIES LIBRARY_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/src)

if(LHAPDF_LIBRARIES MATCHES "NOTFOUND")
    target_link_libraries(${PROJECT_NAME} ${PYQUEN_LIBRARIES} )
else()
    target_link_libraries(${PROJECT_NAME} ${PYQUEN_LIBRARIES} ${LHAPDF_LIBRARIES})
endif()

if(HyTest)#HydjetTest
    if(ifHepMC3)
        add_executable(${PROJECT_NAME}_test ${PROJECT_SOURCE_DIR}/test/TestHepMC3)
        target_include_directories(${PROJECT_NAME}_test PRIVATE ${PROJECT_SOURCE_DIR}/test)
        target_include_directories(${PROJECT_NAME}_test PUBLIC ${HEPMC3_INCLUDE_DIR} ${ROOT_INCLUDE_DIRS} )
        target_link_libraries(${PROJECT_NAME}_test ${PROJECT_NAME} ${HEPMC3_LIBRARIES} ${ROOT_LIBRARIES} )
    elseif(ifHepMC2)
        add_executable(${PROJECT_NAME}_test ${PROJECT_SOURCE_DIR}/test/TestHepMC2)
        target_include_directories(${PROJECT_NAME}_test PRIVATE ${PROJECT_SOURCE_DIR}/test)
        target_link_libraries(${PROJECT_NAME}_test ${ROOT_LIBRARIES} ${HEPMC_LIBRARIES} ${PROJECT_NAME})
    else()
        add_executable(${PROJECT_NAME}_test ${PROJECT_SOURCE_DIR}/test/RunHadronSourceHISTO.cxx)
        target_include_directories(${PROJECT_NAME}_test PRIVATE ${PROJECT_SOURCE_DIR}/interface)
        target_include_directories(${PROJECT_NAME}_test PUBLIC ${ROOT_INCLUDE_DIRS})
        target_link_libraries(${PROJECT_NAME}_test ${PROJECT_NAME} ${ROOT_LIBRARIES})
    endif()

    if(NOT DoSysInstall)
        # the RPATH to be used when installing, but only if it's not a system directory
        LIST(FIND CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES "${library_install_perfix}" isSystemDir)
        IF("${isSystemDir}" STREQUAL "-1")
            SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
            set_target_properties(${PROJECT_NAME}_test PROPERTIES INSTALL_RPATH "$ORIGIN/../${CMAKE_INSTALL_LIBDIR}")
        ENDIF("${isSystemDir}" STREQUAL "-1")
        #target_compile_definitions(${PROJECT_NAME}_test PUBLIC -DverNumb=${PROJECT_VERSION})
        #set_target_properties(${PROJECT_NAME} PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR})
        install(FILES ${PROJECT_SOURCE_DIR}/interface/TextFileReader.h DESTINATION ${public_headers_install_perfix})
        install(FILES ${PROJECT_SOURCE_DIR}/test/tunes/${TUNE} DESTINATION ${CMAKE_INSTALL_PREFIX} RENAME Hy2Input)
        install(FILES ${PROJECT_SOURCE_DIR}/test/tunes/${PYTHIA_TUNE} DESTINATION ${CMAKE_INSTALL_PREFIX} RENAME PythiaTune)
    endif()
    add_compile_definitions(TBLES_FOLDER="${CMAKE_INSTALL_FULL_DATADIR}")
else()#HydjetTest
    message(STATUS " * Hydjet2 * Creating the library...")
endif()#HydjetTest

    install(FILES ${data_files_Hydjet2} DESTINATION ${data_install_perfix})
    install(FILES ${public_headers_Hydjet2} DESTINATION ${public_headers_install_perfix})

#---Install build products---------------------------------------------------
install(TARGETS ${PROJECT_NAME} LIBRARY DESTINATION ${library_install_perfix}
    #PUBLIC_HEADER DESTINATION ${public_headers_install_perfix}
    #RUNTIME DESTINATION ${binary_install_perfix}
    #DATA DESTINATION ${data_install_perfix}
    )

if(HyTest)
    install(TARGETS ${PROJECT_NAME}_test DESTINATION ${binary_install_perfix})
endif()
