<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
add_test_python(TestBunykRayCastFunction.py VolumeRendering)
add_test_python(TestPTZSweep.py VolumeRendering)
add_test_python(volRCRotateClip.py VolumeRendering)
add_test_python(volTM2DRotateClip.py VolumeRendering)
add_test_python(VolumePickerCrop.py VolumeRendering)
add_test_python(volTM3DCompressedCropRegions.py VolumeRendering)
add_test_python(volTM3DCropRegions.py VolumeRendering)
add_test_python(volTM3DRotateClip.py VolumeRendering)
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
vtk_add_test_python(TestBunykRayCastFunction.py)
vtk_add_test_python(TestLODProp3D.py)
vtk_add_test_python(TestPTZSweep.py)
vtk_add_test_python(gaussian.py)
vtk_add_test_python(volRCClipPlanes.py)
vtk_add_test_python(volRCCropRegions.py)
vtk_add_test_python(volRCRotateClip.py)
vtk_add_test_python(volTM2DCropRegions.py)
vtk_add_test_python(volTM2DRotateClip.py)
vtk_add_test_python(VolumeOutlineSource.py)
vtk_add_test_python(VolumeOutlineSourceClipped.py)
vtk_add_test_python(VolumePickerCrop.py)
vtk_add_test_python(cursor3D.py)
vtk_add_test_python(volTM3DCompressedCropRegions.py)
vtk_add_test_python(volTM3DCropRegions.py)
vtk_add_test_python(volTM3DRotateClip.py)
vtk_add_test_python(TestFixedPointRayCasterLinear.py NO_RT)
vtk_add_test_python(TestFixedPointRayCasterLinearCropped.py NO_RT)
vtk_add_test_python(TestFixedPointRayCasterNearest.py NO_RT)
vtk_add_test_python(TestFixedPointRayCasterNearestCropped.py NO_RT)
vtk_add_test_python(VolumePicker.py NO_RT)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b
=======
>>>>>>> upstream/4.1.0+dfsg+1

set_tests_properties(vtkRenderingVolumePython-volTM3DCompressedCropRegions
  PROPERTIES TIMEOUT 250)
set_tests_properties(vtkRenderingVolumePython-volTM3DCropRegions
  PROPERTIES TIMEOUT 250)
set_tests_properties(vtkRenderingVolumePython-volTM3DRotateClip
  PROPERTIES TIMEOUT 80)
<<<<<<< HEAD

if (VTK_DATA_ROOT)
  add_test_python(TestLODProp3D.py VolumeRendering)
  add_test_python(gaussian.py VolumeRendering)
  add_test_python(volRCClipPlanes.py VolumeRendering)
  add_test_python(volRCCropRegions.py VolumeRendering)
  add_test_python(volTM2DCropRegions.py VolumeRendering)
  add_test_python(VolumeOutlineSource.py VolumeRendering)
  add_test_python(VolumeOutlineSourceClipped.py VolumeRendering)
  add_test_python(cursor3D.py VolumeRendering)
  add_test_python1(TestFixedPointRayCasterLinear.py Baseline/VolumeRendering)
  add_test_python1(TestFixedPointRayCasterLinearCropped.py Baseline/VolumeRendering)
  add_test_python1(TestFixedPointRayCasterNearest.py Baseline/VolumeRendering)
  add_test_python1(TestFixedPointRayCasterNearestCropped.py Baseline/VolumeRendering)
  add_test_python1(VolumePicker.py Baseline/VolumeRendering)
endif()
=======
>>>>>>> upstream/4.1.0+dfsg+1
