project(vtkLocalExample)
cmake_minimum_required(VERSION 2.8)

# Find and load VTK settings.
if(NOT VTK_BINARY_DIR)
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
  find_package(VTK 6.0 REQUIRED NO_MODULE)
=======
#  find_package(VTK 6.1 REQUIRED NO_MODULE)
  find_package(VTK vtkCommonCore)
>>>>>>> upstream/4.1.0
=======
  find_package(VTK 6.0 REQUIRED NO_MODULE)
>>>>>>> 4.0b
=======
#  find_package(VTK 6.1 REQUIRED NO_MODULE)
  find_package(VTK vtkCommonCore)
>>>>>>> upstream/4.1.0+dfsg+1
  include(${VTK_USE_FILE})
endif()

include(${VTK_CMAKE_DIR}/vtkExternalModuleMacros.cmake)

vtk_module(vtkLocalExample
  DEPENDS
  vtkCommonCore
)

include_directories(SYSTEM
  ${VTK_INCLUDE_DIRS}
)

# Source files.
set(vtkLOCAL_SRCS
  vtkLocalExample.cxx
)

# Build and link library.
vtk_module_library(vtkLocalExample ${vtkLOCAL_SRCS})
