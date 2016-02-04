cmake_minimum_required(VERSION 2.8.5 FATAL_ERROR)
if(POLICY CMP0025)
  cmake_policy(SET CMP0025 NEW) # CMake 3.0
endif()
if(POLICY CMP0053)
  cmake_policy(SET CMP0053 NEW) # CMake 3.1
endif()

<<<<<<< HEAD
PROJECT (VisualizationAlgorithms)

if(NOT VTK_BINARY_DIR)
  find_package(VTK COMPONENTS
    vtkCommonCore
    vtkCommonDataModel
    vtkFiltersCore
    vtkFiltersModeling
    vtkIOXML
    vtkInteractionStyle
    vtkRenderingCore
    vtkRenderingOpenGL
)
  include(${VTK_USE_FILE})
endif()
=======
project (VisualizationAlgorithms)

find_package(VTK COMPONENTS
  vtkCommonCore
  vtkCommonDataModel
  vtkFiltersCore
  vtkFiltersModeling
  vtkIOXML
  vtkInteractionStyle
  vtkRendering${VTK_RENDERING_BACKEND}
  vtkTestingRendering
)
include(${VTK_USE_FILE})
>>>>>>> upstream/4.1.0+dfsg+1

add_executable(TubesWithVaryingRadiusAndColors MACOSX_BUNDLE TubesWithVaryingRadiusAndColors.cxx)
add_executable(FilledContours MACOSX_BUNDLE FilledContours.cxx)
add_executable(BandedContours MACOSX_BUNDLE BandedContours.cxx)

target_link_libraries(TubesWithVaryingRadiusAndColors ${VTK_LIBRARIES})
target_link_libraries(FilledContours ${VTK_LIBRARIES})
target_link_libraries(BandedContours ${VTK_LIBRARIES})

if(BUILD_TESTING)
  if(vtkTestingRendering_LOADED)
    ######## Regression Testing ########
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
    set(KIT VisualizationAlgorithmsExamples)
    set(MyTests
        TestFilledContours.cxx
        TestBandedContours.cxx
        TestTubesWithVaryingRadiusAndColors.cxx
    )

    include(vtkTestingObjectFactory)

    add_executable(${KIT}CxxTests ${KIT}CxxTests.cxx ${MyTests})
    target_link_libraries(${KIT}CxxTests ${VTK_LIBRARIES})

    add_test(NAME ${KIT}-TubesWithVaryingRadiusAndColors
             COMMAND ${KIT}CxxTests
             TestTubesWithVaryingRadiusAndColors)
    if (VTK_DATA_ROOT)
      add_test(NAME ${KIT}-FilledContours
               COMMAND ${KIT}CxxTests
               TestFilledContours
               ${VTK_DATA_ROOT}/Data/filledContours.vtp 10)
      add_test(NAME ${KIT}-BandedContours
               COMMAND ${KIT}CxxTests
               TestBandedContours
               ${VTK_DATA_ROOT}/Data/filledContours.vtp 10)
    endif()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
    set(vtk-example VisualizationAlgorithmsExamples)
    set(TestFilledContours_ARGS "DATA{${VTK_TEST_INPUT_DIR}/filledContours.vtp}" 10)
    set(TestBandedContours_ARGS "DATA{${VTK_TEST_INPUT_DIR}/filledContours.vtp}" 10)
    vtk_add_test_cxx(${vtk-example}CxxTests tests
      TestTubesWithVaryingRadiusAndColors.cxx
      TestFilledContours.cxx
      TestBandedContours.cxx
      )
    vtk_test_cxx_executable(${vtk-example}CxxTests tests
      RENDERING_FACTORY
      )
  endif()
endif()
