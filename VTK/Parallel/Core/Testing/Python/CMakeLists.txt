<<<<<<< HEAD
add_test_python(TestPolyDataPieces.py Parallel)
if (VTK_DATA_ROOT)
  add_test_python(TestUnstructuredPieces.py Parallel)
endif()
=======
vtk_add_test_python(TestPolyDataPieces.py)
vtk_add_test_python(TestUnstructuredPieces.py)
>>>>>>> upstream/4.1.0
