<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
if (VTK_DATA_ROOT)
  add_test_python(ParticleReader.py IO)
  add_test_python(Plot3D IO)
  add_test_python(Plot3DScalars.py IO)
  add_test_python(Plot3DVectors.py IO)
  add_test_python(TestAVSucdReader.py IO)
  add_test_python(TestGAMBITReader.py IO)
  # add_test_python(TestPolygonWriters.py IO) # needs vtkCGMWriter (not built)
  add_test_python(TestXYZMol.py IO)
  add_test_python(caffeine.py IO)
  add_test_python(motor.py Graphics)
  add_test_python(testHexaPenta.py Graphics)
  add_test_python(TestChacoReader.py IO)
  add_test_python(TestSimplePointsReader.py IO)
  add_test_python(TestPlot3DMeta.py IO)
endif ()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
vtk_add_test_python(ParticleReader.py)
vtk_add_test_python(Plot3D NO_VALID)
vtk_add_test_python(Plot3DScalars.py)
vtk_add_test_python(Plot3DVectors.py)
vtk_add_test_python(TestAVSucdReader.py)
vtk_add_test_python(TestGAMBITReader.py)
# vtk_add_test_python(TestPolygonWriters.py) # needs vtkCGMWriter (not built)
vtk_add_test_python(TestXYZMol.py)
vtk_add_test_python(caffeine.py)
vtk_add_test_python(motor.py)
vtk_add_test_python(testHexaPenta.py)
vtk_add_test_python(TestChacoReader.py)
vtk_add_test_python(TestSimplePointsReader.py)
vtk_add_test_python(TestPlot3DMeta.py)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
