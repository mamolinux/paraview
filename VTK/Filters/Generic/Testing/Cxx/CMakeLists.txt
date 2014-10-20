# Tests with data
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
if(VTK_DATA_ROOT)
  set(NEEDS_DATA
=======
vtk_add_test_cxx(TestGenericStreamTracer.cxx)
vtk_add_test_cxx(
>>>>>>> upstream/4.1.0
=======
if(VTK_DATA_ROOT)
  set(NEEDS_DATA
>>>>>>> 4.0b
=======
vtk_add_test_cxx(TestGenericStreamTracer.cxx)
vtk_add_test_cxx(
>>>>>>> upstream/4.1.0+dfsg+1
  TestGenericClip.cxx
  TestGenericContourFilter.cxx
  TestGenericCutter.cxx
  TestGenericDataSetTessellator.cxx
  TestGenericGeometryFilter.cxx
  TestGenericGlyph3DFilter.cxx
  TestGenericProbeFilter.cxx
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
  TestGenericStreamTracer.cxx
  )
endif()
vtk_tests(BASELINEDIR GenericFiltering DATADIR ${VTK_DATA_ROOT}
  ${NEEDS_DATA}
  otherCreation.cxx)
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
  otherCreation.cxx,NO_VALID
  )

vtk_test_cxx_executable(${vtk-module}CxxTests)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
