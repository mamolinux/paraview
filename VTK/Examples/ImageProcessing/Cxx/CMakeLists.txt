cmake_minimum_required(VERSION 2.8.5 FATAL_ERROR)

PROJECT(ImageProcessing)

find_package(VTK COMPONENTS
  vtkIOImage
  vtkImagingCore
  vtkInteractionStyle
  vtkRenderingOpenGL
  vtkTestingRendering
)
include(${VTK_USE_FILE})

add_executable(ImageSlicing MACOSX_BUNDLE ImageSlicing.cxx)
target_link_libraries(ImageSlicing ${VTK_LIBRARIES})

if(BUILD_TESTING)
  if(vtkTestingRendering_LOADED)
<<<<<<< HEAD
    ######## Regression Testing ########
    set(KIT ImageProcessingExamples)
    set(MyTests TestImageSlicing.cxx)

    include(vtkTestingObjectFactory)
    add_executable(${KIT}CxxTests ${KIT}CxxTests.cxx ${MyTests})
    target_link_libraries(${KIT}CxxTests ${VTK_LIBRARIES})

      if (VTK_DATA_ROOT)
        add_test(NAME ${KIT}-ImageSlicing COMMAND ${KIT}CxxTests
          TestImageSlicing ${VTK_DATA_ROOT}/Data/headsq/quarter)
      endif()
=======
   ######## Regression Testing ########
   set(vtk-example ImageProcessingExamples)
   set(TestImageSlicing_ARGS ${VTK_TEST_DATA_DIR}/Data/headsq/quarter)
   vtk_add_test_cxx(
     TestImageSlicing.cxx
     )
   vtk_test_cxx_executable(${vtk-example}CxxTests RENDERING_FACTORY)
>>>>>>> upstream/4.1.0
 endif()
endif()
