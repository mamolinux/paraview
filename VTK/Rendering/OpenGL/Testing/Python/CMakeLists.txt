<<<<<<< HEAD
add_test_python(TestFreetypeTextOverlay.py Rendering)
add_test_python(TestFreetypeTextMapperBigger.py Rendering)

if (VTK_DATA_ROOT)
  add_test_python1(TestFreetypeTextMapper.py Baseline/Rendering)
endif()
=======
vtk_add_test_python(TestFreetypeTextOverlay.py)
vtk_add_test_python(TestFreetypeTextMapper.py NO_RT)
vtk_add_test_python(TestFreetypeTextMapperBigger.py)
>>>>>>> upstream/4.1.0
