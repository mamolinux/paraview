<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
set(testswithdata)
if (VTK_DATA_ROOT)
  set(testswithdata
    TestQuadRotationalExtrusionMultiBlock.cxx
  )
endif()

create_test_sourcelist(Tests ${vtk-module}CxxTests.cxx
<<<<<<< HEAD
=======
vtk_add_test_cxx(
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
vtk_add_test_cxx(
>>>>>>> upstream/4.1.0+dfsg+1
  TestButterflyScalars.cxx
  TestNamedColorsIntegration.cxx
  TestPolyDataPointSampler.cxx
  TestQuadRotationalExtrusion.cxx
<<<<<<< HEAD
  TestRotationalExtrusion.cxx
  TestSelectEnclosedPoints.cxx
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
  ${testswithdata}

  EXTRA_INCLUDE vtkTestDriver.h
)

vtk_module_test_executable(${vtk-module}CxxTests ${Tests})

set(TestsToRun ${Tests})
list(REMOVE_ITEM TestsToRun ${vtk-module}CxxTests.cxx)

# Add all the executables
foreach(test ${TestsToRun})
  get_filename_component(TName ${test} NAME_WE)
  if(VTK_DATA_ROOT)
    add_test(NAME ${vtk-module}Cxx-${TName}
      COMMAND ${vtk-module}CxxTests ${TName}
        -D ${VTK_DATA_ROOT}
        -T ${VTK_TEST_OUTPUT_DIR}
        -V Baseline/Graphics/${TName}.png)
  else()
    add_test(NAME ${vtk-module}Cxx-${TName}
      COMMAND ${vtk-module}CxxTests ${TName})
  endif()
endforeach()
<<<<<<< HEAD
=======
  )
vtk_test_cxx_executable(${vtk-module}CxxTests)
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
  TestQuadRotationalExtrusionMultiBlock.cxx
  TestRotationalExtrusion.cxx
  TestSelectEnclosedPoints.cxx
  )
vtk_test_cxx_executable(${vtk-module}CxxTests)
>>>>>>> upstream/4.1.0+dfsg+1
