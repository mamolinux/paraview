vtk_add_test_cxx(${vtk-module}CxxTests tests
  TestGenericStreamTracer.cxx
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
  UnitTestGenericGeometryFilter.cxx,NO_VALID,NO_DATA
  )

vtk_test_cxx_executable(${vtk-module}CxxTests tests)
