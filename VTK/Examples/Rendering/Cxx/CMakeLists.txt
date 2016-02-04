cmake_minimum_required(VERSION 2.8.5 FATAL_ERROR)
if(POLICY CMP0025)
  cmake_policy(SET CMP0025 NEW) # CMake 3.0
endif()
if(POLICY CMP0053)
  cmake_policy(SET CMP0053 NEW) # CMake 3.1
endif()

PROJECT (Rendering)

if(NOT VTK_SOURCE_DIR)
  message(ERROR " Cannot build Rendering examples without VTK_SOURCE_DIR")
endif()

<<<<<<< HEAD
if(NOT VTK_BINARY_DIR)
  find_package(VTK COMPONENTS
    vtkCommonCore
    vtkFiltersSources
    vtkRenderingCore
    vtkRenderingOpenGL
    vtkInteractionStyle
  )
  include(${VTK_USE_FILE})
endif()
=======
find_package(VTK COMPONENTS
  vtkCommonCore
  vtkFiltersSources
  vtkInteractionStyle
  vtkRendering${VTK_RENDERING_BACKEND}
)
include(${VTK_USE_FILE})
>>>>>>> upstream/4.1.0+dfsg+1

set(RENDERING_EXAMPLES_SRCS
  Cylinder
  SpecularSpheres
  DiffuseSpheres
  AmbientSpheres
<<<<<<< HEAD
  MaterialObjects
=======
#  MaterialObjects
>>>>>>> upstream/4.1.0+dfsg+1
  )

foreach(name ${RENDERING_EXAMPLES_SRCS})
  add_executable(${name} MACOSX_BUNDLE ${name}.cxx)
  target_link_libraries(${name} ${VTK_LIBRARIES} )
endforeach()
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b

if(vtkTestingCore_LOADED)
  include_directories(
    # in support of SurfaceLICDemo that includes
    # TestSurfaceLIC.h from the dir below
    ${VTK_SOURCE_DIR}/Rendering/HybridOpenGL/Testing/Cxx
  )
  add_executable(SurfaceLICDemo MACOSX_BUNDLE   SurfaceLICDemo.cxx)
  target_link_libraries(SurfaceLICDemo ${VTK_LIBRARIES} )
endif()
<<<<<<< HEAD
=======
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
