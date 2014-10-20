if(NOT VTK_OPENGL_HAS_OSMESA)
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
  add_test_python(TestImagePlaneWidget.py Widgets)
  if (VTK_DATA_ROOT)
    add_test_python1(TestBoxWidget.py Baseline/Widgets)
    add_test_python1(TestInteractorEventRecorder.py Baseline/Widgets)
    add_test_python1(TestSphereWidget.py Baseline/Widgets)
    add_test_python1(TestTextWidget.py Baseline/Widgets)
  endif()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
  vtk_add_test_python(TestImagePlaneWidget.py)
  vtk_add_test_python(TestBoxWidget.py NO_RT)
  vtk_add_test_python(TestInteractorEventRecorder.py NO_RT)
  vtk_add_test_python(TestSphereWidget.py NO_RT)
  vtk_add_test_python(TestTextWidget.py NO_RT)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1
endif()
