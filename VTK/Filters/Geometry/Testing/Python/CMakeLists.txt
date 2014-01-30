<<<<<<< HEAD
if(VTK_DATA_ROOT)
  add_test_python(dataSetSurfaceFilter.py Graphics)
  add_test_python(geomFilter.py Graphics)
  add_test_python(officeStreamPoints.py Graphics)
  add_test_python(rectGrid.py Graphics)
endif()
=======
vtk_add_test_python(dataSetSurfaceFilter.py)
vtk_add_test_python(geomFilter.py)
vtk_add_test_python(officeStreamPoints.py)
vtk_add_test_python(rectGrid.py)
vtk_add_test_python(structuredGridBlanking.py)
>>>>>>> upstream/4.1.0
