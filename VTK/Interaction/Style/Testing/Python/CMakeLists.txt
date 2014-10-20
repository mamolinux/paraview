if(NOT VTK_OPENGL_HAS_OSMESA)
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
  add_test_python(TestFlyTo.py Rendering)

  if (VTK_DATA_ROOT)
    add_test_python(TestStyleRubberBandZoom.py Rendering)
    add_test_python(TestInteractorStyleTerrain.py Rendering)
    add_test_python1(TestStyleBaseSpike.py Baseline/Rendering)
    add_test_python1(TestStyleJoystickActor.py Baseline/Rendering)
    add_test_python1(TestStyleJoystickCamera.py Baseline/Rendering)
    add_test_python1(TestStyleTerrain.py Baseline/Rendering)
    add_test_python1(TestStyleTrackballActor.py Baseline/Rendering)
    add_test_python1(TestStyleTrackballCamera.py Baseline/Rendering)
  endif()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
  vtk_add_test_python(TestFlyTo.py)
  vtk_add_test_python(TestStyleRubberBandZoom.py)
  vtk_add_test_python(TestInteractorStyleTerrain.py)
  vtk_add_test_python(TestStyleBaseSpike.py NO_RT)
  vtk_add_test_python(TestStyleJoystickActor.py NO_RT)
  vtk_add_test_python(TestStyleJoystickCamera.py NO_RT)
  vtk_add_test_python(TestStyleTerrain.py NO_RT)
  vtk_add_test_python(TestStyleTrackballActor.py NO_RT)
  vtk_add_test_python(TestStyleTrackballCamera.py NO_RT)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
endif()
