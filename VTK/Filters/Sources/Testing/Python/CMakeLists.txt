<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
add_test_python(Disk.py Graphics)
add_test_python(OSCone.py Graphics)
add_test_python(TestButtonSource.py Graphics)
add_test_python(TestRegularPolygonSource.py Graphics)
add_test_python(coneResolution.py Graphics)
add_test_python(glyph2D.py Graphics)

if(VTK_DATA_ROOT)
  add_test_python1(TestPlatonicSolids.py Baseline/Graphics)
endif()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
vtk_add_test_python(Disk.py)
vtk_add_test_python(OSCone.py)
vtk_add_test_python(TestButtonSource.py)
vtk_add_test_python(TestRegularPolygonSource.py)
vtk_add_test_python(coneResolution.py)
vtk_add_test_python(glyph2D.py)
vtk_add_test_python(TestPlatonicSolids.py NO_RT)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
