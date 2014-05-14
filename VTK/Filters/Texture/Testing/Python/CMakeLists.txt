<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
add_test_python(AutomaticPlaneGeneration.py Graphics)
add_test_python(cylMap.py Graphics)
add_test_python(socbal.py Graphics)
add_test_python(triangularTCoords.py Graphics)

if (VTK_DATA_ROOT)
  add_test_python(textureThreshold.py Graphics)
endif()
<<<<<<< HEAD
=======
vtk_add_test_python(AutomaticPlaneGeneration.py)
vtk_add_test_python(cylMap.py)
vtk_add_test_python(socbal.py)
vtk_add_test_python(textureThreshold.py)
vtk_add_test_python(triangularTCoords.py)
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
