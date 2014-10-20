<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
>>>>>>> 4.0b
add_test_python(CamBlur.py Rendering)
add_test_python(ImageActorStressed.py Rendering)
add_test_python(NoLightGeneration.py Graphics)
add_test_python(PolyDataMapperAllPolygons.py Graphics)
add_test_python(PolyDataMapperAllWireframe.py Graphics)
add_test_python(ScalarBar.py Rendering)
add_test_python(TestCameraInterpolator.py Graphics)
add_test_python(TestMapperLUT.py)
add_test_python(TestOnePoint.py Rendering)
# add_test_python(TestParallelCoordinates.py Rendering) # disabled in TCL too
add_test_python(TestRotate.py Graphics)
add_test_python(TestTransformInterpolator.py Graphics)
add_test_python(TestTriangleStripCellColor.py Rendering)
add_test_python(TransformConcatenation.py Graphics)
add_test_python(TransformCoverage.py Graphics)
add_test_python(TransformImageData.py Graphics)
add_test_python(TransformPolyData.py Graphics)
add_test_python(assembly.py Rendering)
add_test_python(cameraWarpedCone.py Graphics)
add_test_python(cowHair.py Graphics)
add_test_python(cowHair2.py Graphics)
add_test_python(pickCells.py Rendering)
add_test_python(propAssembly.py Rendering)
add_test_python(rotations.py Rendering)
add_test_python(stereoDresdenMace.py Graphics)
add_test_python(PickerWithLocator.py Rendering)
add_test_python(SurfacePickerWithTexture.py Rendering)
add_test_python(TestGenericVertexAttributesGLSL.py Rendering)
add_test_python(TestLeaderActor2D.py Rendering)
add_test_python(TestOpacity2.py Rendering)
add_test_python(TestTransformCoordinateSystems.py Graphics)
add_test_python(TestWindowToImageTransparency.py Rendering)
add_test_python(TexturedSphere.py Rendering)

if(VTK_USE_CG_SHADERS)
  add_test_python(TestGenericVertexAttributesCg.py Rendering)
  add_test_python(TestCgShader.py Rendering)
endif()
<<<<<<< HEAD
=======
=======
>>>>>>> upstream/4.1.0+dfsg+1
vtk_add_test_python(CamBlur.py)
vtk_add_test_python(ImageActor.py)
vtk_add_test_python(ImageActorStressed.py)
vtk_add_test_python(NoLightGeneration.py)
vtk_add_test_python(PolyDataMapperAllPolygons.py)
vtk_add_test_python(PolyDataMapperAllWireframe.py)
vtk_add_test_python(ScalarBar.py)
vtk_add_test_python(TestCameraInterpolator.py)
vtk_add_test_python(TestMapperLUT.py NO_DATA NO_VALID)
vtk_add_test_python(TestOnePoint.py)
# vtk_add_test_python(TestParallelCoordinates.py) # disabled in TCL too
vtk_add_test_python(TestRotate.py)
vtk_add_test_python(TestTransformInterpolator.py)
vtk_add_test_python(TestTriangleStripCellColor.py)
vtk_add_test_python(TransformConcatenation.py)
vtk_add_test_python(TransformCoverage.py)
vtk_add_test_python(TransformImageData.py)
vtk_add_test_python(TransformPolyData.py)
vtk_add_test_python(assembly.py)
vtk_add_test_python(cameraWarpedCone.py)
vtk_add_test_python(cowHair.py)
vtk_add_test_python(cowHair2.py)
vtk_add_test_python(pickCells.py)
vtk_add_test_python(propAssembly.py)
vtk_add_test_python(rendererSource.py)
vtk_add_test_python(rotations.py)
vtk_add_test_python(stereoDresdenMace.py)
vtk_add_test_python(PickerWithLocator.py)
vtk_add_test_python(SurfacePickerWithTexture.py)
# XML shader code removed, test needs rewriting for new API
#vtk_add_test_python(TestGenericVertexAttributesGLSL.py)
vtk_add_test_python(TestLeaderActor2D.py)
vtk_add_test_python(TestOpacity2.py)
vtk_add_test_python(TestOpacityVectors.py)
vtk_add_test_python(TestTransformCoordinateSystems.py)
vtk_add_test_python(TestWindowToImageTransparency.py)
vtk_add_test_python(TexturedSphere.py)
vtk_add_test_python(cells.py NO_RT)
<<<<<<< HEAD
>>>>>>> upstream/4.1.0
=======
>>>>>>> 4.0b

if(VTK_USE_GLSL_SHADERS)
  add_test_python(TestGLSLShader.py Rendering)
endif()

if (VTK_DATA_ROOT)
  add_test_python(ImageActor.py Rendering)
  add_test_python(rendererSource.py Rendering)
  add_test_python1(cells.py Baseline/Rendering)
=======

if(VTK_USE_GLSL_SHADERS)
  vtk_add_test_python(TestGLSLShader.py)
>>>>>>> upstream/4.1.0+dfsg+1
endif()
