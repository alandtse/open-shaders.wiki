<!--
DEBUG INFORMATION (hidden):
-->

# Buffer Table (generated on 2026-12-26 04:56:39)

|Register|Feature|                     Type                     |                      Name                      |                                                                                                           File                                                                                                           |Shaders|                                 Struct Analysis                                |
|--------|-------|----------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|--------------------------------------------------------------------------------|
|   b0   |       |                   `cbuffer`                  |                  BC6HEncodeCB                  |                                        [DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)                                        | P+V+VR|                [Unmatched](#hlsl-bc6hencodecb-bc6hencodecshlsl)                |
|   b0   |       |                   `cbuffer`                  |                     BlendCB                    |                              [Upscaling/FoveatedRender/SubrectBlendCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectBlendCS.hlsl#L7)                              | P+V+VR|                  [Unmatched](#hlsl-blendcb-subrectblendcshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                BoundaryConstants               |                  [ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl#L5)                  | P+V+VR|            [Unmatched](#hlsl-boundaryconstants-depthboundarycshlsl)            |
|   b0   |       |                   `cbuffer`                  |                   BoundsData                   |                                              [LODShadows/RayBounds.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/RayBounds.cs.hlsl#L5)                                              | P+V+VR|                  [Unmatched](#hlsl-boundsdata-rayboundscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                     BuildCB                    |                                  [ExtendedMaterials/HeightPyramid.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/HeightPyramid.cs.hlsl#L18)                                  | P+V+VR|                 [Unmatched](#hlsl-buildcb-heightpyramidcshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                                         [ISVolumetricLightingBlurHCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L18)                                         | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurhcshlsl)           |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                                         [ISVolumetricLightingBlurVCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L18)                                         | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurvcshlsl)           |
|   b0   |       |                   `cbuffer`                  |                     Capture                    |               [ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl#L4)               | P+V+VR|            [Unmatched](#hlsl-capture-orthographicheightcapturehlsl)            |
|   b0   |       |                   `cbuffer`                  |                     Capture                    |                      [ScreenSpacePhysicalParticles/RadialDepthCapture.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/RadialDepthCapture.hlsl#L4)                      | P+V+VR|                [Unmatched](#hlsl-capture-radialdepthcapturehlsl)               |
|   b0   |       |                   `cbuffer`                  |                   CasterData                   |                                                    [LODShadows/Caster.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L3)                                                    | P+V+VR|                    [Unmatched](#hlsl-casterdata-casterhlsl)                    |
|   b0   |       |                   `cbuffer`                  |                  CategoryMask                  |                             [Upscaling/NeuralRendering/CategoryMaskCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/CategoryMaskCS.hlsl#L3)                             | P+V+VR|               [Unmatched](#hlsl-categorymask-categorymaskcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                 ClearHMDMaskCB                 |                                            [Upscaling/ClearHMDMaskCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/ClearHMDMaskCS.hlsl#L10)                                            | P+V+VR|              [Unmatched](#hlsl-clearhmdmaskcb-clearhmdmaskcshlsl)              |
|   b0   |       |                   `cbuffer`                  |             CloudBoundaryParameters            |                                            [PhysicalSky/CloudBoundary.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L7)                                            | P+V+VR|          [Unmatched](#hlsl-cloudboundaryparameters-cloudboundaryhlsl)          |
|   b0   |       |                   `cbuffer`                  |              ColorCorrectionParams             |                                          [Effects11/ColorCorrectionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ColorCorrectionCS.hlsl#L1)                                          | P+V+VR|         [Unmatched](#hlsl-colorcorrectionparams-colorcorrectioncshlsl)         |
|   b0   |       |                   `cbuffer`                  |                  ColorTransfer                 |                             [Upscaling/NeuralRendering/ColorTransfer.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransfer.hlsli#L9)                             | P+V+VR|               [Unmatched](#hlsl-colortransfer-colortransferhlsli)              |
|   b0   |       |                   `cbuffer`                  |                  CompositeData                 |                                            [Upscaling/CompositeRainCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CompositeRainCS.hlsl#L8)                                            | P+V+VR|              [Unmatched](#hlsl-compositedata-compositeraincshlsl)              |
|   b0   |       |                   `cbuffer`                  |                  CopyConstants                 |                               [PostProcessing/Composite/composite.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L19)                               | P+V+VR|                [Unmatched](#hlsl-copyconstants-compositepshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   CopyParams                   |                                       [LightLimitFix/ShadowDepthCopy.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthCopy.hlsl#L12)                                       | P+V+VR|                [Unmatched](#hlsl-copyparams-shadowdepthcopyhlsl)               |
|   b0   |       |                   `cbuffer`                  |                 CrossSectionCB                 |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L19)                                    | P+V+VR|            [Unmatched](#hlsl-crosssectioncb-cloudcrosssectioncshlsl)           |
|   b0   |       |                   `cbuffer`                  |                   CullParams                   |                                   [GrassOptimizations/GrassCullingCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L16)                                   | P+V+VR|                [Unmatched](#hlsl-cullparams-grasscullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                      Debug                     |               [ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl#L4)               | P+V+VR|             [Unmatched](#hlsl-debug-orthographicheightdebugcshlsl)             |
|   b0   |       |                   `cbuffer`                  |                      Debug                     |                      [ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl#L6)                      | P+V+VR|                 [Unmatched](#hlsl-debug-radialdepthdebugcshlsl)                |
|   b0   |       |                   `cbuffer`                  |               DepthCopyConstants               |                             [Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl#L4)                             | P+V+VR|            [Unmatched](#hlsl-depthcopyconstants-depthtopereyecshlsl)           |
|   b0   |       |                   `cbuffer`                  |               DiskPhaseConstants               |                                          [PhysicalSky/DiskPhaseLut.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/DiskPhaseLut.cs.hlsl#L4)                                          | P+V+VR|            [Unmatched](#hlsl-diskphaseconstants-diskphaselutcshlsl)            |
|   b0   |       |                   `cbuffer`                  |                  DitherParams                  |                                                     [Effects11/CopyPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/CopyPS.hlsl#L4)                                                     | P+V+VR|                   [Unmatched](#hlsl-ditherparams-copypshlsl)                   |
|   b0   |       |                   `cbuffer`                  |                   DrawParams                   |                                             [SnowDeformation/Common.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L10)                                             | P+V+VR|                    [Unmatched](#hlsl-drawparams-commonhlsli)                   |
|   b0   |       |                   `cbuffer`                  |                  EyeCropParams                 |                                         [Effects11/EyeCropCopyDepthPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyDepthPS.hlsl#L5)                                         | P+V+VR|             [Unmatched](#hlsl-eyecropparams-eyecropcopydepthpshlsl)            |
|   b0   |       |                   `cbuffer`                  |                  EyeCropParams                 |                                              [Effects11/EyeCropCopyPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyPS.hlsl#L5)                                              | P+V+VR|               [Unmatched](#hlsl-eyecropparams-eyecropcopypshlsl)               |
|   b0   |       |                   `cbuffer`                  |                 FocusParameters                |                          [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L4)                          | P+V+VR|                 [Unmatched](#hlsl-focusparameters-focuscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    HiZParams                   |                                               [Common/HiZ/GrassHiZCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L13)                                               | P+V+VR|                   [Unmatched](#hlsl-hizparams-grasshizcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                 ImageParameters                |             [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L14)             | P+V+VR|           [Unmatched](#hlsl-imageparameters-diffraction_imagecshlsl)           |
|   b0   |       |                   `cbuffer`                  |                 ImageParameters                |                          [PostProcessing/PhysicalLensImaging/image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L6)                          | P+V+VR|                 [Unmatched](#hlsl-imageparameters-imagecshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                ImagingParameters               |                         [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L13)                         | P+V+VR|                                                                                |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                                  [Upscaling/DepthRefractionUpscalePS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L25)                                  | P+V+VR|            [Unmatched](#hlsl-jittercb-depthrefractionupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                                   [Upscaling/UnderwaterMaskUpscalePS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/UnderwaterMaskUpscalePS.hlsl#L22)                                   | P+V+VR|             [Unmatched](#hlsl-jittercb-underwatermaskupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                 LensParameters                 |                            [PostProcessing/PhysicalLensFlare/optics.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L21)                            | P+V+VR|                                                                                |
|   b0   |       |                   `cbuffer`                  |                    MaskData                    |                                             [LODShadows/FilterMask.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L4)                                             | P+V+VR|                  [Unmatched](#hlsl-maskdata-filtermaskcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  MatrixBuffer                  |                                                 [VR/InSceneOverlay.vs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/InSceneOverlay.vs.hlsl#L4)                                                 | P+V+VR|              [Unmatched](#hlsl-matrixbuffer-insceneoverlayvshlsl)              |
|   b0   |       |                   `cbuffer`                  |                 MediumDispatch                 |                                         [ViewAtmosphere/Integrate.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Integrate.cs.hlsl#L11)                                         | P+V+VR|                [Unmatched](#hlsl-mediumdispatch-integratecshlsl)               |
|   b0   |       |                   `cbuffer`                  |                 MediumDispatch                 |                                   [ViewAtmosphere/LightScattering.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L15)                                   | P+V+VR|             [Unmatched](#hlsl-mediumdispatch-lightscatteringcshlsl)            |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L26)                    | P+V+VR|            [Unmatched](#hlsl-motionblurcb-motionblur_blurpasscshlsl)           |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |              [PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L16)              | P+V+VR|         [Unmatched](#hlsl-motionblurcb-motionblur_horizontalpasscshlsl)        |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |                [PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L17)                | P+V+VR|          [Unmatched](#hlsl-motionblurcb-motionblur_neighborpasscshlsl)         |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |                [PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L16)                | P+V+VR|          [Unmatched](#hlsl-motionblurcb-motionblur_verticalpasscshlsl)         |
|   b0   |       |                   `cbuffer`                  |                  MotionOffset                  |                             [Upscaling/NeuralRendering/MotionOffsetCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/MotionOffsetCS.hlsl#L4)                             | P+V+VR|               [Unmatched](#hlsl-motionoffset-motionoffsetcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                OcclusionCameraCB               |                                              [ReverseZ/OccluderBoxVS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderBoxVS.hlsl#L14)                                              | P+V+VR|             [Unmatched](#hlsl-occlusioncameracb-occluderboxvshlsl)             |
|   b0   |       |                   `cbuffer`                  |                    Openings                    |                                         [InteriorSun/PhysicalOpenings.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L3)                                         | P+V+VR|                [Unmatched](#hlsl-openings-physicalopeningshlsl)                |
|   b0   |       |                   `cbuffer`                  |                      Paint                     |                      [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L4)                      | P+V+VR|                    [Unmatched](#hlsl-paint-actorlookuphlsl)                    |
|   b0   |       |                   `cbuffer`                  |                      Pane                      |                                             [InteriorSun/WindowShadow.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/WindowShadow.hlsl#L3)                                             | P+V+VR|                    [Unmatched](#hlsl-pane-windowshadowhlsl)                    |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                                           [RunGrass.hlsl:622](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L622)                                                           | P+V+VR|                    [Unmatched](#hlsl-perframe-rungrasshlsl)                    |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                              [HDRDisplay/HDROutputCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/HDROutputCS.hlsl#L15)                                              | P+V+VR|                   [Unmatched](#hlsl-perframe-hdroutputcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                           [HDRDisplay/UIBrightnessCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/UIBrightnessCS.hlsl#L10)                                           | P+V+VR|                 [Unmatched](#hlsl-perframe-uibrightnesscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                      [LightLimitFix/ClusterBuildingCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterBuildingCS.hlsl#L6)                                      | P+V+VR|                [Unmatched](#hlsl-perframe-clusterbuildingcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                       [LightLimitFix/ClusterCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L4)                                       | P+V+VR|                [Unmatched](#hlsl-perframe-clustercullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                        [LightLimitFix/ShadowDemandCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L12)                                        | P+V+VR|                 [Unmatched](#hlsl-perframe-shadowdemandcshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                   [LightLimitFix/ShadowDepthPyramidCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthPyramidCS.hlsl#L9)                                   | P+V+VR|              [Unmatched](#hlsl-perframe-shadowdepthpyramidcshlsl)              |
|   b0   |       |                   `cbuffer`                  |                   PerFrameCB                   |                                     [GrassCollision/CollisionUpdateCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L4)                                     | P+V+VR|               [Unmatched](#hlsl-perframecb-collisionupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                     PerPass                    |                                         [UnderwaterFogToDepthOfField.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L32)                                         | P+V+VR|           [Unmatched](#hlsl-perpass-underwaterfogtodepthoffieldhlsl)           |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                        [DistantTree.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L187)                                                        | P+V+VR|                 [Unmatched](#hlsl-pertechnique-distanttreehlsl)                |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                             [Effect.hlsl:487](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L487)                                                             | P+V+VR|                   [Unmatched](#hlsl-pertechnique-effecthlsl)                   |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                    [ISVolumetricLightingAccumulateCS.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L36)                                    | P+V+VR|      [Unmatched](#hlsl-pertechnique-isvolumetriclightingaccumulatecshlsl)      |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                       [ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingRaymarchCS.hlsl#L4)                                       | P+V+VR|       [Unmatched](#hlsl-pertechnique-isvolumetriclightingraymarchcshlsl)       |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                           [Lighting.hlsl:878](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L878)                                                           | P+V+VR|                  [Unmatched](#hlsl-pertechnique-lightinghlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                           [Particle.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L111)                                                           | P+V+VR|                  [Unmatched](#hlsl-pertechnique-particlehlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                            [Utility.hlsl:440](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L440)                                                            | P+V+VR|                   [Unmatched](#hlsl-pertechnique-utilityhlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                              [Water.hlsl:398](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L398)                                                              | P+V+VR|                    [Unmatched](#hlsl-pertechnique-waterhlsl)                   |
|   b0   |       |                   `cbuffer`                  |               PhysicalSnowRender               |                                     [PhysicalSnow/PhysicalSnowShared.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L23)                                     | P+V+VR|          [Unmatched](#hlsl-physicalsnowrender-physicalsnowsharedhlsl)          |
|   b0   |       |                   `cbuffer`                  |                 ProbeConstants                 |                                                [VR/DynamicNearClipCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/DynamicNearClipCS.hlsl#L11)                                                | P+V+VR|             [Unmatched](#hlsl-probeconstants-dynamicnearclipcshlsl)            |
|   b0   |       |                   `cbuffer`                  |                   RCASConfig                   |                                                 [Upscaling/RCAS/RCAS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/RCAS/RCAS.hlsl#L28)                                                 | P+V+VR|                     [Unmatched](#hlsl-rcasconfig-rcashlsl)                     |
|   b0   |       |                   `cbuffer`                  |              RedistributionParams              |                                      [PhysicalSnow/SnowRedistribution.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L5)                                      | P+V+VR|         [Unmatched](#hlsl-redistributionparams-snowredistributionhlsl)         |
|   b0   |       |                   `cbuffer`                  |                 RenderSettings                 |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L26)                                 | P+V+VR|           [Unmatched](#hlsl-rendersettings-physicalleavessharedhlsl)           |
|   b0   |       |                   `cbuffer`                  |               SSPPFrameConstants               |                  [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:294](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L294)                  | P+V+VR|            [Unmatched](#hlsl-ssppframeconstants-particlecommonhlsli)           |
|   b0   |       |                   `cbuffer`                  |                 ShadowUpdateCB                 |                                       [TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainShadows/ShadowUpdate.cs.hlsl#L4)                                       | P+V+VR|              [Unmatched](#hlsl-shadowupdatecb-shadowupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                      Shape                     |                                             [InteriorSun/OpeningShell.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/OpeningShell.hlsl#L1)                                             | P+V+VR|                    [Unmatched](#hlsl-shape-openingshellhlsl)                   |
|   b0   |       |                   `cbuffer`                  |                 SolverConstants                |                 [ScreenSpacePhysicalParticles/Fields/WindFieldSolver.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSolver.hlsli#L4)                 | P+V+VR|             [Unmatched](#hlsl-solverconstants-windfieldsolverhlsli)            |
|   b0   |       |                   `cbuffer`                  |                    SpdParams                   |                                                      [Common/HiZ/SPD.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L50)                                                      | P+V+VR|                      [Unmatched](#hlsl-spdparams-spdhlsl)                      |
|   b0   |       |                   `cbuffer`                  |            SpecularMapFilterSettings           |                                [DynamicCubemaps/SpecularIrradianceCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/SpecularIrradianceCS.hlsl#L16)                                | P+V+VR|      [Unmatched](#hlsl-specularmapfiltersettings-specularirradiancecshlsl)     |
|   b0   |       |                   `cbuffer`                  |                    StretchCB                   |                            [Upscaling/FoveatedRender/SubrectStretchCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectStretchCS.hlsl#L8)                            | P+V+VR|                [Unmatched](#hlsl-stretchcb-subrectstretchcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                  SunMaskParams                 |                                        [Effects11/AdaptationSunMaskPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/AdaptationSunMaskPS.hlsl#L4)                                        | P+V+VR|            [Unmatched](#hlsl-sunmaskparams-adaptationsunmaskpshlsl)            |
|   b0   |       |                   `cbuffer`                  |                     Survey                     |                                          [PhysicalSnow/ElevatedSurvey.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L6)                                          | P+V+VR|                  [Unmatched](#hlsl-survey-elevatedsurveyhlsl)                  |
|   b0   |       |                   `cbuffer`                  |                TemporalSmoothCB                |                   [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L9)                   | P+V+VR|        [Unmatched](#hlsl-temporalsmoothcb-peripherytemporalsmoothcshlsl)       |
|   b0   |       |                   `cbuffer`                  |                   UpdateData                   |                                      [DynamicCubemaps/CaptureCommon.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L30)                                      | P+V+VR|                [Unmatched](#hlsl-updatedata-capturecommonhlsli)                |
|   b0   |       |                   `cbuffer`                  |                  UpdateParams                  |                                        [SnowDeformation/UpdateParams.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/UpdateParams.hlsli#L9)                                        | P+V+VR|                [Unmatched](#hlsl-updateparams-updateparamshlsli)               |
|   b0   |       |                   `cbuffer`                  |                  UpscalingData                 |                                           [Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L3)                                           | P+V+VR|              [Unmatched](#hlsl-upscalingdata-encodetexturescshlsl)             |
|   b0   |       |                   `cbuffer`                  |                 VolumetricFogCB                |                          [ExponentialHeightFog/VolumetricFogCSCommon.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogCSCommon.hlsli#L8)                          | P+V+VR|          [Unmatched](#hlsl-volumetricfogcb-volumetricfogcscommonhlsli)         |
|   b0   |       |                   `cbuffer`                  |                   VoxelDebug                   |                       [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L5)                       | P+V+VR|                  [Unmatched](#hlsl-voxeldebug-voxeldebughlsl)                  |
|   b0   |       |                   `cbuffer`                  |                   WarpParams                   |                                       [LightLimitFix/ShadowDepthWarp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthWarp.hlsl#L11)                                       | P+V+VR|                [Unmatched](#hlsl-warpparams-shadowdepthwarphlsl)               |
|   b0   |       |                   `cbuffer`                  |                   WaterField                   |                                          [PhysicalBlood/WaterBloodCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L21)                                          | P+V+VR|                 [Unmatched](#hlsl-waterfield-waterbloodcshlsl)                 |
|   b1   |       |                   `cbuffer`                  |                 AutoExposureCB                 |                              [PostProcessing/Composite/composite.ps.hlsl:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L120)                              | P+V+VR|                [Unmatched](#hlsl-autoexposurecb-compositepshlsl)               |
|   b1   |       |                   `cbuffer`                  |                 AutoExposureCB                 |                         [PostProcessing/HistogramAutoExposure/common.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/HistogramAutoExposure/common.hlsli#L1)                         | P+V+VR|                  [Unmatched](#hlsl-autoexposurecb-commonhlsli)                 |
|   b1   |       |                   `cbuffer`                  |                     BloomCB                    |                                    [PostProcessing/CODBloom/bloom.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/CODBloom/bloom.ps.hlsl#L19)                                    | P+V+VR|                     [Unmatched](#hlsl-bloomcb-bloompshlsl)                     |
|   b1   |       |                   `cbuffer`                  |                   BlurBuffer                   |                                                 [Menu/BackgroundBlur.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlur.hlsli#L4)                                                 | P+V+VR|                [Unmatched](#hlsl-blurbuffer-backgroundblurhlsli)               |
|   b1   |       |                   `cbuffer`                  |                    BorderCB                    |                                     [PostProcessing/Border/border.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L11)                                     | P+V+VR|                    [Unmatched](#hlsl-bordercb-bordercshlsl)                    |
|   b1   |       |                   `cbuffer`                  |                    BorderCB                    |                             [PostProcessing/Border/border\_clear\_mv.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border_clear_mv.cs.hlsl#L9)                             | P+V+VR|                [Unmatched](#hlsl-bordercb-border_clear_mvcshlsl)               |
|   b1   |       |                   `cbuffer`                  |                       CB                       |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L13)                                       | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                       CB                       |                                          [PhysicalSky/NdfGenerate.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L16)                                          | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                       CB                       |                                              [PhysicalSky/NdfNoise.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfNoise.cs.hlsl#L8)                                              | P+V+VR|                      [Unmatched](#hlsl-cb-ndfnoisecshlsl)                      |
|   b1   |       |                   `cbuffer`                  |                    CameraCB                    |                                        [PostProcessing/Camera/camera.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Camera/camera.hlsli#L5)                                        | P+V+VR|                     [Unmatched](#hlsl-cameracb-camerahlsli)                    |
|   b1   |       |                   `cbuffer`                  |              CameraMotionVectorsCB             |                                      [Upscaling/CameraMotionVectorsPS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CameraMotionVectorsPS.hlsl#L7)                                      | P+V+VR|       [Unmatched](#hlsl-cameramotionvectorscb-cameramotionvectorspshlsl)       |
|   b1   |       |                   `cbuffer`                  |              CameraTableParameters             |                        [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L187)                        | P+V+VR|              [Unmatched](#hlsl-cameratableparameters-tracecshlsl)              |
|   b1   |       |                   `cbuffer`                  |                  CopyConstants                 |                                               [PostProcessing/copy.ps.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/copy.ps.hlsl#L7)                                               | P+V+VR|                   [Unmatched](#hlsl-copyconstants-copypshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                 DispatchParams                 |                                  [GrassOptimizations/GrassCullingCS.hlsl:107](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L107)                                  | P+V+VR|              [Unmatched](#hlsl-dispatchparams-grasscullingcshlsl)              |
|   b1   |       |                   `cbuffer`                  |                      DoFCB                     |                                          [PostProcessing/DoF/dof.cs.hlsl:155](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L155)                                          | P+V+VR|                       [Unmatched](#hlsl-dofcb-dofcshlsl)                       |
|   b1   |       |                   `cbuffer`                  |               ExposureParameters               |                           [PostProcessing/PhysicalLensFlare/exposure.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/exposure.hlsli#L5)                           | P+V+VR|               [Unmatched](#hlsl-exposureparameters-exposurehlsli)              |
|   b1   |       |                   `cbuffer`                  |                    GainReuse                   |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L22)                               | P+V+VR|                  [Unmatched](#hlsl-gainreuse-gainreusecshlsl)                  |
|   b1   |       |                   `cbuffer`                  |               GhostWaveParameters              |                       [PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L7)                       | P+V+VR|             [Unmatched](#hlsl-ghostwaveparameters-ghost_wavecshlsl)            |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                            [PostProcessing/PhysicalGlare/aperture.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L29)                            | P+V+VR|                    [Unmatched](#hlsl-glarecb-aperturecshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                           [PostProcessing/PhysicalGlare/composite.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L28)                           | P+V+VR|                   [Unmatched](#hlsl-glarecb-compositecshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                                 [PostProcessing/PhysicalGlare/fft.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/fft.cs.hlsl#L19)                                 | P+V+VR|                      [Unmatched](#hlsl-glarecb-fftcshlsl)                      |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L22)                            | P+V+VR|                    [Unmatched](#hlsl-glarecb-multiplycshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L29)                                 | P+V+VR|                      [Unmatched](#hlsl-glarecb-psfcshlsl)                      |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                             [PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L6)                             | P+V+VR|                    [Unmatched](#hlsl-glarecb-tearfilmcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                           [PostProcessing/PhysicalGlare/threshold.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L20)                           | P+V+VR|                   [Unmatched](#hlsl-glarecb-thresholdcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |               HeightOverlayParams              |                       [SnowDeformation/SnowDeformationHeightOverlayCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationHeightOverlayCS.hlsl#L3)                       | P+V+VR|    [Unmatched](#hlsl-heightoverlayparams-snowdeformationheightoverlaycshlsl)   |
|   b1   |       |                   `cbuffer`                  |              HeightUpdateConstants             |                [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L4)                | P+V+VR|      [Unmatched](#hlsl-heightupdateconstants-orthographicheightupdatehlsl)     |
|   b1   |       |                   `cbuffer`                  |               LensFlareConstants               |                               [PostProcessing/LensFlare/lensflare.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L14)                               | P+V+VR|              [Unmatched](#hlsl-lensflareconstants-lensflarecshlsl)             |
|   b1   |       |                   `cbuffer`                  |               LensFlareConstants               |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L41)                           | P+V+VR|            [Unmatched](#hlsl-lensflareconstants-lensflare_fftcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                 LocalContactCB                 |                                   [ScreenSpaceShadows/LocalContactCS.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L45)                                   | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                 LocalExposureCB                |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L16)                       | P+V+VR|             [Unmatched](#hlsl-localexposurecb-localexposurecshlsl)             |
|   b1   |       |                   `cbuffer`                  |               LocalNdfParameters               |                                              [PhysicalSky/LocalNdf.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L1)                                              | P+V+VR|              [Unmatched](#hlsl-localndfparameters-localndfcshlsl)              |
|   b1   |       |                   `cbuffer`                  |             LocalPressureConstants             |        [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L13)        | P+V+VR|     [Unmatched](#hlsl-localpressureconstants-windfieldlocalpressurecshlsl)     |
|   b1   |       |                   `cbuffer`                  |                     LowRes                     |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L26)                                  | P+V+VR|                     [Unmatched](#hlsl-lowres-lowrescshlsl)                     |
|   b1   |       |                   `cbuffer`                  |                   Parameters                   |                                                    [TexturePreview.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TexturePreview.cs.hlsl#L3)                                                    | P+V+VR|               [Unmatched](#hlsl-parameters-texturepreviewcshlsl)               |
|   b1   |       |                   `cbuffer`                  |                   Parameters                   |                                   [PhysicalSky/CloudNoiseGenerate.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudNoiseGenerate.cs.hlsl#L17)                                   | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                   Parameters                   |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L10)                                     | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                    PerFrame                    |                                       [ScreenSpaceShadows/RaymarchCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/RaymarchCS.hlsl#L16)                                       | P+V+VR|                   [Unmatched](#hlsl-perframe-raymarchcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerFrameSSS                  |                                     [SubsurfaceScattering/SSSCommon.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SSSCommon.hlsli#L13)                                     | P+V+VR|                  [Unmatched](#hlsl-perframesss-ssscommonhlsli)                 |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                             [Effect.hlsl:494](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L494)                                                             | P+V+VR|                    [Unmatched](#hlsl-permaterial-effecthlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                           [Lighting.hlsl:885](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L885)                                                           | P+V+VR|                   [Unmatched](#hlsl-permaterial-lightinghlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                           [RunGrass.hlsl:703](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L703)                                                           | P+V+VR|                   [Unmatched](#hlsl-permaterial-rungrasshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                            [Utility.hlsl:449](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L449)                                                            | P+V+VR|                   [Unmatched](#hlsl-permaterial-utilityhlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                              [Water.hlsl:415](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L415)                                                              | P+V+VR|                    [Unmatched](#hlsl-permaterial-waterhlsl)                    |
|   b1   |       |                   `cbuffer`                  |            PhysicalBloodSharedRender           |                                  [PhysicalBlood/PhysicalBloodShared.hlsl:104](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L104)                                  | P+V+VR|      [Unmatched](#hlsl-physicalbloodsharedrender-physicalbloodsharedhlsl)      |
|   b1   |       |                   `cbuffer`                  |            PhysicalBloodSharedRender           |                           [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L12)                           | P+V+VR|  [Unmatched](#hlsl-physicalbloodsharedrender-physicalbloodsplatstoragecshlsl)  |
|   b1   |       |                   `cbuffer`                  |                     SSGICB                     |                                               [ScreenSpaceGI/common.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/common.hlsli#L27)                                               | P+V+VR|                      [Unmatched](#hlsl-ssgicb-commonhlsli)                     |
|   b1   |       |                   `cbuffer`                  |               SSPPCollisionFrame               |  [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollisionFrame.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollisionFrame.hlsli#L5)  | P+V+VR|        [Unmatched](#hlsl-ssppcollisionframe-particlecollisionframehlsli)       |
|   b1   |       |                   `cbuffer`                  |                  StereoBlendCB                 |                                                    [VR/StereoBlendCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/StereoBlendCS.hlsl#L23)                                                    | P+V+VR|               [Unmatched](#hlsl-stereoblendcb-stereoblendcshlsl)               |
|   b1   |       |                   `cbuffer`                  |                  StereoSyncCB                  |                                     [ScreenSpaceShadows/StereoSyncCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/StereoSyncCS.hlsl#L30)                                     | P+V+VR|                [Unmatched](#hlsl-stereosynccb-stereosynccshlsl)                |
|   b1   |       |                   `cbuffer`                  |                   SunRaysData                  |                                                 [Effects11/SunRaysPS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/SunRaysPS.hlsl#L21)                                                 | P+V+VR|                  [Unmatched](#hlsl-sunraysdata-sunrayspshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                                         [ISVolumetricLightingBlurHCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L24)                                         | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurhcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                                         [ISVolumetricLightingBlurVCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L24)                                         | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurvcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                                      [Effects11/VolumetricRaysCommon.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/VolumetricRaysCommon.hlsli#L4)                                      | P+V+VR|               [Unmatched](#hlsl-vldata-volumetricrayscommonhlsli)              |
|   b1   |       |                   `cbuffer`                  |                 VRPostProcessCB                |                                                  [VR/VRPostProcessCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L20)                                                  | P+V+VR|             [Unmatched](#hlsl-vrpostprocesscb-vrpostprocesscshlsl)             |
|   b1   |       |                   `cbuffer`                  |                VRStereoOptParams               |                                      [VRStereoOptimizations/cbuffers.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/cbuffers.hlsli#L7)                                      | P+V+VR|               [Unmatched](#hlsl-vrstereooptparams-cbuffershlsli)               |
|   b1   |       |                   `cbuffer`                  |                   VignetteCB                   |                                  [PostProcessing/Vignette/vignette.ps.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Vignette/vignette.ps.hlsl#L6)                                  | P+V+VR|                  [Unmatched](#hlsl-vignettecb-vignettepshlsl)                  |
|   b1   |       |                   `cbuffer`                  |            VolumetricCloudConstants            |                                         [PhysicalSky/Volumetrics.cs.hlsl:145](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L145)                                         | P+V+VR|                                                                                |
|   b10  |       |                   `cbuffer`                  |                   BonesBuffer                  |                                                      [Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Skinned.hlsli#L9)                                                      | P+V+VR|                   [Unmatched](#hlsl-bonesbuffer-skinnedhlsli)                  |
|   b10  |       |                   `cbuffer`                  |                  FurShellData                  |                                                [FurShells/FurShells.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/FurShells/FurShells.hlsli#L10)                                                | P+V+VR|                                                                                |
|   b10  |       |                   `cbuffer`                  |                   GrassBucket                  |                                                           [RunGrass.hlsl:205](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L205)                                                           | P+V+VR|                   [Unmatched](#hlsl-grassbucket-rungrasshlsl)                  |
|   b10  |       |                   `cbuffer`                  |             PhysicalBloodWaterField            |                                           [PhysicalBlood/WaterBlood.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBlood.hlsli#L15)                                           | P+V+VR|           [Unmatched](#hlsl-physicalbloodwaterfield-waterbloodhlsli)           |
|   b11  |       |                   `cbuffer`                  |               AlphaTestRefBuffer               |                                                           [Lighting.hlsl:985](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L985)                                                           | P+V+VR|               [Unmatched](#hlsl-alphatestrefbuffer-lightinghlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                        [DistantTree.hlsl:174](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L174)                                                        | P+V+VR|                [Unmatched](#hlsl-alphatestrefcb-distanttreehlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                             [Effect.hlsl:481](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L481)                                                             | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-effecthlsl)                  |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                           [RunGrass.hlsl:630](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L630)                                                           | P+V+VR|                 [Unmatched](#hlsl-alphatestrefcb-rungrasshlsl)                 |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                                [Sky.hlsl:340](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L340)                                                                | P+V+VR|                    [Unmatched](#hlsl-alphatestrefcb-skyhlsl)                   |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                            [Utility.hlsl:487](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L487)                                                            | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-utilityhlsl)                 |
|   b11  |       |                   `cbuffer`                  |              IndexedTexcoordBuffer             |                                                             [Effect.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L171)                                                             | P+V+VR|               [Unmatched](#hlsl-indexedtexcoordbuffer-effecthlsl)              |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                                        [DistantTree.hlsl:180](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L180)                                                        | P+V+VR|                   [Unmatched](#hlsl-perframe-distanttreehlsl)                  |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                                  [Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/FrameBuffer.hlsli#L7)                                                  | P+V+VR|                  [Unmatched](#hlsl-perframe-framebufferhlsli)                  |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                                             [Effect.hlsl:113](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L113)                                                             | P+V+VR|                    [Unmatched](#hlsl-vs_perframe-effecthlsl)                   |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                                           [Lighting.hlsl:231](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L231)                                                           | P+V+VR|                   [Unmatched](#hlsl-vs_perframe-lightinghlsl)                  |
|   b13  |       |                   `cbuffer`                  |               CoatingCoordinates               |               [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L13)               | P+V+VR|           [Unmatched](#hlsl-coatingcoordinates-actorgenerateduvhlsli)          |
|   b13  |       |                   `cbuffer`                  |                    VRValues                    |                                                          [Common/VR.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/VR.hlsli#L17)                                                          | P+V+VR|                       [Unmatched](#hlsl-vrvalues-vrhlsli)                      |
|   b13  |       |                   `cbuffer`                  |                    VRValues                    |                                             [SnowDeformation/Common.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L45)                                             | P+V+VR|                     [Unmatched](#hlsl-vrvalues-commonhlsli)                    |
|   b2   |       |                   `cbuffer`                  |           CloudAmbientVolumeConstants          |                                           [PhysicalSky/CloudAmbient.hlsli:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L31)                                           | P+V+VR|        [Unmatched](#hlsl-cloudambientvolumeconstants-cloudambienthlsli)        |
|   b2   |       |                   `cbuffer`                  |                 LocalExposureCB                |                               [PostProcessing/Composite/composite.ps.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L60)                               | P+V+VR|               [Unmatched](#hlsl-localexposurecb-compositepshlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                       [BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L63)                                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-bloodsplatterhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                         [DistantTree.hlsl:65](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L65)                                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-distanttreehlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                             [Effect.hlsl:501](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L501)                                                             | P+V+VR|                    [Unmatched](#hlsl-pergeometry-effecthlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L45)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isalphablendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                  [ISApplyReflections.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L22)                                                  | P+V+VR|              [Unmatched](#hlsl-pergeometry-isapplyreflectionshlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [ISApplyVolumetricLighting.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L33)                                           | P+V+VR|          [Unmatched](#hlsl-pergeometry-isapplyvolumetriclightinghlsl)          |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                              [ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L19)                                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isblurhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                              [ISCompositeLensFlareVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L27)                              | P+V+VR|    [Unmatched](#hlsl-pergeometry-iscompositelensflarevolumetriclightinghlsl)   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                              [ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCopy.hlsl#L20)                                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-iscopyhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                      [ISDepthOfField.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L46)                                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdepthoffieldhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                      [ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L18)                                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdoublevisionhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L21)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isdownsamplehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                               [ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISExp.hlsl#L15)                                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isexphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                      [ISFullScreenVR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISFullScreenVR.hlsl#L15)                                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-isfullscreenvrhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                               [ISHDR.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L33)                                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ishdrhlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                       [ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L20)                                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-isiblensflarehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                 [ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L29)                                                 | P+V+VR|             [Unmatched](#hlsl-pergeometry-islightingcompositehlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                          [ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLocalMap.hlsl#L16)                                                          | P+V+VR|                  [Unmatched](#hlsl-pergeometry-islocalmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                               [ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISMap.hlsl#L15)                                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ismaphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                             [ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISNoise.hlsl#L43)                                                             | P+V+VR|                   [Unmatched](#hlsl-pergeometry-isnoisehlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRadialBlur.hlsl#L16)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isradialblurhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [ISReflectionsRayTracing.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L36)                                             | P+V+VR|           [Unmatched](#hlsl-pergeometry-isreflectionsraytracinghlsl)           |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISRefraction.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L20)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isrefractionhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                           [ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOBlur.hlsl#L16)                                                           | P+V+VR|                  [Unmatched](#hlsl-pergeometry-issaoblurhlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISSAOCameraZ.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOCameraZ.hlsl#L17)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaocamerazhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                      [ISSAOComposite.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L32)                                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-issaocompositehlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                         [ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOMinify.hlsl#L16)                                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaominifyhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                       [ISSimpleColor.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L23)                                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-issimplecolorhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISTemporalAA.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L32)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-istemporalaahlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                         [ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISUpsampleDynamicResolution.hlsl#L15)                                         | P+V+VR|         [Unmatched](#hlsl-pergeometry-isupsampledynamicresolutionhlsl)         |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L17)                                                | P+V+VR|             [Unmatched](#hlsl-pergeometry-isvolumetriclightinghlsl)            |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                        [ISWaterBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L30)                                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterblendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                 [ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L71)                                                 | P+V+VR|             [Unmatched](#hlsl-pergeometry-iswaterdisplacementhlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                         [ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterFlow.hlsl#L15)                                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterflowhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                          [ISWorldMap.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L19)                                                          | P+V+VR|                  [Unmatched](#hlsl-pergeometry-isworldmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                           [LensFlare.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LensFlare.hlsl#L37)                                                           | P+V+VR|                  [Unmatched](#hlsl-pergeometry-lensflarehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                           [Lighting.hlsl:943](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L943)                                                           | P+V+VR|                   [Unmatched](#hlsl-pergeometry-lightinghlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                           [Particle.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L390)                                                           | P+V+VR|                   [Unmatched](#hlsl-pergeometry-particlehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                           [RunGrass.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L111)                                                           | P+V+VR|                   [Unmatched](#hlsl-pergeometry-rungrasshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                                [Sky.hlsl:334](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L334)                                                                | P+V+VR|                     [Unmatched](#hlsl-pergeometry-skyhlsl)                     |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                            [Utility.hlsl:455](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L455)                                                            | P+V+VR|                   [Unmatched](#hlsl-pergeometry-utilityhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                              [Water.hlsl:433](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L433)                                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-waterhlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                   [RealRain/Curtains.hlsl:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L78)                                                   | P+V+VR|                   [Unmatched](#hlsl-pergeometry-curtainshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                    [RealRain/Layers.hlsl:183](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L183)                                                    | P+V+VR|                    [Unmatched](#hlsl-pergeometry-layershlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                    [ReverseZ/OccluderDepthDownscalePS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderDepthDownscalePS.hlsl#L9)                                    | P+V+VR|           [Unmatched](#hlsl-pergeometry-occluderdepthdownscalepshlsl)          |
|   b2   |       |                   `cbuffer`                  |                 PeripheralData                 |                                   [Upscaling/NeuralRendering/LowResCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L7)                                   | P+V+VR|                 [Unmatched](#hlsl-peripheraldata-lowrescshlsl)                 |
|   b2   |       |                   `cbuffer`                  |            SSPPEmitterFrameConstants           |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L94)            | P+V+VR|     [Unmatched](#hlsl-ssppemitterframeconstants-particleemittercommonhlsli)    |
|   b3   |       |                   `cbuffer`                  |              CSUtilityPerGeometry              |                                                       [Common/Color.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Color.hlsli#L25)                                                       | P+V+VR|               [Unmatched](#hlsl-csutilitypergeometry-colorhlsli)               |
|   b3   |       |                   `cbuffer`                  |                   CompositeCB                  |                              [PostProcessing/Composite/composite.ps.hlsl:203](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L203)                              | P+V+VR|                 [Unmatched](#hlsl-compositecb-compositepshlsl)                 |
|   b3   |       |                   `cbuffer`                  |           SSPPLifecycleFrameConstants          |                  [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L327)                  | P+V+VR|       [Unmatched](#hlsl-sspplifecycleframeconstants-particlecommonhlsli)       |
|   b3   |       |                   `cbuffer`                  |                   SpringField                  |                                             [Common/GrassWindSpring.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassWindSpring.hlsli#L34)                                             | P+V+VR|                                                                                |
|   b3   |       |                   `cbuffer`                  |                   SpringField                  |                                              [Common/TreeWindSpring.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TreeWindSpring.hlsli#L28)                                              | P+V+VR|                                                                                |
|   b3   |       |                   `cbuffer`                  |                 StrictLightData                |                                        [LightLimitFix/LightLimitFix.hlsli:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L20)                                        | P+V+VR|                                                                                |
|   b4   |       |                   `cbuffer`                  |                CoatingParameters               |                    [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L8)                    | P+V+VR|             [Unmatched](#hlsl-coatingparameters-actorcoatingshlsl)             |
|   b4   |       |                   `cbuffer`                  |                CoatingParameters               |                     [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L11)                     | P+V+VR|              [Unmatched](#hlsl-coatingparameters-actorlookuphlsl)              |
|   b4   |       |                   `cbuffer`                  |                   NativeBins                   |     [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L5)     | P+V+VR|              [Unmatched](#hlsl-nativebins-nativeparticlebincshlsl)             |
|   b4   |       |                   `cbuffer`                  |                  NativeImport                  |[ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl#L16)| P+V+VR|           [Unmatched](#hlsl-nativeimport-nativeparticlenewborncshlsl)          |
|   b4   |       |                   `cbuffer`                  |                 NativeMaterial                 |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L11)   | P+V+VR|           [Unmatched](#hlsl-nativematerial-nativeparticlerenderhlsl)           |
|   b4   |       |                   `cbuffer`                  |                    PerShader                   |                                                [Common/Permutation.hlsli:123](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Permutation.hlsli#L123)                                                | P+V+VR|                  [Unmatched](#hlsl-pershader-permutationhlsli)                 |
|   b4   |       |                   `cbuffer`                  |        PhysicalBloodWeaponEmitterNewborn       |                    [PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl#L6)                    | P+V+VR|                                                                                |
|   b4   |       |                   `cbuffer`                  |           PhysicalLeavesCanopyNewborn          |                         [PhysicalLeaves/PhysicalLeavesCanopyNewbornCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesCanopyNewbornCS.hlsl#L3)                         | P+V+VR|[Unmatched](#hlsl-physicalleavescanopynewborn-physicalleavescanopynewborncshlsl)|
|   b4   |       |                   `cbuffer`                  |                PointLightParams                |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L11)                   | P+V+VR|          [Unmatched](#hlsl-pointlightparams-particlepointlightcshlsl)          |
|   b4   |       |                   `cbuffer`                  |                  RestingInputs                 |                  [ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli#L16)                  | P+V+VR|              [Unmatched](#hlsl-restinginputs-particlerestinghlsli)             |
|   b4   |       |                   `cbuffer`                  |                  TransportData                 |                                         [PhysicalSnow/SnowTransport.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowTransport.hlsli#L10)                                         | P+V+VR|               [Unmatched](#hlsl-transportdata-snowtransporthlsli)              |
|   b4   |       |                   `cbuffer`                  |               VoxelLightingUpdate              |                                            [PhysicalSky/CloudVoxel.hlsli:238](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudVoxel.hlsli#L238)                                            | P+V+VR|             [Unmatched](#hlsl-voxellightingupdate-cloudvoxelhlsli)             |
|   b5   |       |                   `cbuffer`                  |                  GhostChannel                  |                               [PostProcessing/PhysicalLensFlare/beam.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L17)                               | P+V+VR|                    [Unmatched](#hlsl-ghostchannel-beamhlsl)                    |
|   b5   |       |                   `cbuffer`                  |                  GhostChannel                  |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L8)                               | P+V+VR|                    [Unmatched](#hlsl-ghostchannel-ghosthlsl)                   |
|   b5   |       |                   `cbuffer`                  |            SSPPRenderFrameConstants            |                  [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:360](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L360)                  | P+V+VR|         [Unmatched](#hlsl-sspprenderframeconstants-particlecommonhlsli)        |
|   b5   |       |                   `cbuffer`                  |                   SharedData                   |                                                  [Common/SharedData.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L13)                                                  | P+V+VR|                  [Unmatched](#hlsl-shareddata-shareddatahlsli)                 |
|   b6   |       |                   `cbuffer`                  |                   FeatureData                  |                                                 [Common/SharedData.hlsli:956](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L956)                                                 | P+V+VR|                                                                                |
|   b6   |       |                   `cbuffer`                  |                SSPPForceMapping                |              [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L15)              | P+V+VR|           [Unmatched](#hlsl-ssppforcemapping-windfieldsamplinghlsli)           |
|   b7   |       |                   `cbuffer`                  |                  EffectMapData                 |                                              [LODShadows/LODShadows.hlsli:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L49)                                              | P+V+VR|                                                                                |
|   b7   |       |                   `cbuffer`                  |                   NativeFrame                  |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L39)   | P+V+VR|             [Unmatched](#hlsl-nativeframe-nativeparticlerenderhlsl)            |
|   b7   |       |                   `cbuffer`                  |           PhysicalBloodTerminalEvent           |                             [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L15)                             | P+V+VR|   [Unmatched](#hlsl-physicalbloodterminalevent-physicalbloodwatereventcshlsl)  |
|   b7   |       |                   `cbuffer`                  |             PhysicalBloodWaterDeath            |                              [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L9)                              | P+V+VR|    [Unmatched](#hlsl-physicalbloodwaterdeath-physicalbloodwaterdeathcshlsl)    |
|   b7   |       |                   `cbuffer`                  |                  RainDrawData                  |                                                            [Particle.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L14)                                                            | P+V+VR|                  [Unmatched](#hlsl-raindrawdata-particlehlsl)                  |
|   b7   |       |                   `cbuffer`                  |               SSPPRibbonConstants              |                    [ScreenSpacePhysicalParticles/Core/ParticleRibbon.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbon.hlsli#L7)                    | P+V+VR|           [Unmatched](#hlsl-ssppribbonconstants-particleribbonhlsli)           |
|   b7   |       |                   `cbuffer`                  |                 SkinPerGeometry                |                                                          [Skin/Skin.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skin/Skin.hlsli#L22)                                                          | P+V+VR|                  [Unmatched](#hlsl-skinpergeometry-skinhlsli)                  |
|   b7   |       |                   `cbuffer`                  |                SnowTerminalFrame               |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L20)                                 | P+V+VR|         [Unmatched](#hlsl-snowterminalframe-physicalsnowterminalcshlsl)        |
|   b7   |       |                   `cbuffer`                  |                       cb7                      |                                                           [RunGrass.hlsl:225](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L225)                                                           | P+V+VR|                       [Unmatched](#hlsl-cb7-rungrasshlsl)                      |
|   b8   |       |                   `cbuffer`                  |                  LLPerGeometry                 |                                                       [Common/Color.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Color.hlsli#L17)                                                       | P+V+VR|                   [Unmatched](#hlsl-llpergeometry-colorhlsli)                  |
|   b8   |       |                   `cbuffer`                  |                  TreeLodWindCB                 |                                                   [TreeWind/TreeWind.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWind/TreeWind.hlsli#L9)                                                   | P+V+VR|                 [Unmatched](#hlsl-treelodwindcb-treewindhlsli)                 |
|   b8   |       |                   `cbuffer`                  |                       cb8                      |                                                           [RunGrass.hlsl:230](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L230)                                                           | P+V+VR|                       [Unmatched](#hlsl-cb8-rungrasshlsl)                      |
|   b9   |       |                   `cbuffer`                  |             GrassOptimizationsEyeCB            |                                                           [RunGrass.hlsl:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L216)                                                           | P+V+VR|             [Unmatched](#hlsl-grassoptimizationseyecb-rungrasshlsl)            |
|   b9   |       |                   `cbuffer`                  |               PreviousBonesBuffer              |                                                      [Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Skinned.hlsli#L4)                                                      | P+V+VR|               [Unmatched](#hlsl-previousbonesbuffer-skinnedhlsli)              |
|   s0   |       |                `SamplerState`                |                  AlbedoSampler                 |                                                 [ISLightingComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L11)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 ApertureSampler                |                               [PostProcessing/PhysicalLensFlare/beam.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L13)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   BakeSampler                  |                               [ExtendedMaterials/TerrainVTLodBake.ps.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/TerrainVTLodBake.ps.hlsl#L25)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 BilinearSampler                |                  [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L20)                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 BilinearSampler                |                           [Upscaling/FoveatedRender/SubrectStretchCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectStretchCS.hlsl#L25)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  BokehSampler                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L27)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ClampSampler                  |                                             [PhysicalSky/LocalNdf.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L17)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ColorSampler                  |                                       [PostProcessing/Camera/camera.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Camera/camera.hlsli#L15)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ColorSampler                  |                               [PostProcessing/LensFlare/lensflare.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L10)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 DensitySampler                 |                                       [ISVolumetricLightingRaymarchCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingRaymarchCS.hlsl#L1)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                           [ISApplyVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L17)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                                        [ISSAOCameraZ.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOCameraZ.hlsl#L13)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                                       [ISSimpleColor.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L17)                                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                                [ISVolumetricLighting.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L11)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                                           [LensFlare.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LensFlare.hlsl#L34)                                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                    [ReverseZ/OccluderDepthDownscalePS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderDepthDownscalePS.hlsl#L7)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 DiffuseSampler                 |                                                   [LODShadows/Caster.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L50)                                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               DisplaceMapSampler               |                                                 [ISWaterDisplacement.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L53)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              DisplaySamplerSampler             |                                                 [ISWaterDisplacement.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L55)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |           DownScaledBlurredHDRSampler          |                                                       [ISIBLensFlare.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L12)                                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   EdgeSampler                  |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L7)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  FieldSampler                  |                                           [PhysicalSky/CloudBoundary.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L26)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  FieldSampler                  |                                             [SnowDeformation/Common.hlsli:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L62)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  FieldSampler                  |                               [SnowDeformation/SnowDeformationProbeCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationProbeCS.hlsl#L7)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 FlowmapSampler                 |                                                         [ISWaterFlow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterFlow.hlsl#L11)                                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 GradingSampler                 |                                  [PostProcessing/ColorGrading/Apply.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Apply.hlsli#L15)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               HeightMap01Sampler               |                                                 [ISWaterDisplacement.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L50)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                HeightMapSampler                |                                                 [ISWaterDisplacement.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L57)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                              [ISBlur.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L13)                                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                              [ISCopy.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCopy.hlsl#L16)                                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                      [ISDepthOfField.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L32)                                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                      [ISFullScreenVR.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISFullScreenVR.hlsl#L12)                                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                               [ISHDR.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L17)                                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                          [ISLocalMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLocalMap.hlsl#L12)                                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                        [ISRadialBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRadialBlur.hlsl#L12)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                          [ISWorldMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L13)                                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LeafSampler                  |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L11)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |             [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L12)             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |               [PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L9)               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |                          [PostProcessing/PhysicalLensImaging/image.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L4)                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |               [ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl#L16)               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L12)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L19)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               LinearClampSampler               |                                          [PhysicalBlood/WaterBloodCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L19)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                                 [DeferredCompositeCS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L39)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                          [ISVolumetricLightingBlurHCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L5)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                          [ISVolumetricLightingBlurVCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L5)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                         [UnderwaterFogToDepthOfField.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L25)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                              [Common/GrassInstance.hlsli:161](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassInstance.hlsli#L161)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                      [DynamicCubemaps/InferCubemapCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/InferCubemapCS.hlsl#L11)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                        [Effects11/AdaptationSunMaskPS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/AdaptationSunMaskPS.hlsl#L2)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                                     [Effects11/CopyPS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/CopyPS.hlsl#L2)                                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                               [Effects11/DownsamplePS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/DownsamplePS.hlsl#L2)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                                 [Effects11/SunRaysPS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/SunRaysPS.hlsl#L13)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L1)                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                                    [IBL/DiffuseIBLCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/DiffuseIBLCS.hlsl#L10)                                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                                [Menu/BackgroundBlur.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlur.hlsli#L12)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                              [PostProcessing/Composite/composite.ps.hlsl:201](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L201)                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                          [PostProcessing/DoF/dof.cs.hlsl:129](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L129)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L47)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L22)                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                           [PostProcessing/PhysicalGlare/composite.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L26)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L8)                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                          [PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L7)                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                         [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L15)                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                    [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L2)                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                           [SnowDeformation/Coverage.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Coverage.hlsli#L13)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                  [Upscaling/DepthRefractionUpscalePS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L16)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                   [Upscaling/UnderwaterMaskUpscalePS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/UnderwaterMaskUpscalePS.hlsl#L15)                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                   [Upscaling/PerfMode/BoxDownscalePS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/PerfMode/BoxDownscalePS.hlsl#L13)                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                     [Upscaling/PerfMode/MenuBGBlitPS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/PerfMode/MenuBGBlitPS.hlsl#L19)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                    [ViewAtmosphere/LightScattering.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L8)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                        [ViewAtmosphere/Reflection.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Reflection.cs.hlsl#L14)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                 [VolumetricShadows/DownsampleShadowCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VolumetricShadows/DownsampleShadowCS.hlsl#L4)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearWrap                   |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:221](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L221)                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   MaskSampler                  |                                            [LODShadows/FilterMask.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L13)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 MaterialSampler                |                                            [InteriorSun/OpeningShell.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/OpeningShell.hlsl#L28)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 MaterialSampler                |                                    [PhysicalSnow/SnowRedistribution.hlsl:155](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L155)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 NoiseMapSampler                |                                                             [ISNoise.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISNoise.hlsl#L39)                                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NoiseSampler                  |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L30)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NoiseSampler                  |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L25)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NoiseSampler                  |                                          [PhysicalSky/NdfGenerate.cs.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L47)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NormalSampler                 |                                             [ISReflectionsRayTracing.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L25)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 OriginalSampler                |                                                               [ISExp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISExp.hlsl#L11)                                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |           PhysicalBloodLinearSampler           |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L68)                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               PointBorderSampler               |                                       [ScreenSpaceShadows/RaymarchCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/RaymarchCS.hlsl#L14)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                PointClampSampler               |                                                [Common/HiZ/GrassHiZCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L6)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  PointSampler                  |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L9)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ReflectionSampler               |                                                              [Water.hlsl:369](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L369)                                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SSRSourceSampler                |                                                  [ISApplyReflections.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L14)                                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                             [Effect.hlsl:434](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L434)                                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                           [RunGrass.hlsl:597](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L597)                                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                                [Sky.hlsl:326](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L326)                                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                            [Utility.hlsl:422](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L422)                                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBloodColor                 |                                                       [BloodSplatter.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L53)                                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                    SampColor                   |                                    [PostProcessing/CODBloom/bloom.ps.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/CODBloom/bloom.ps.hlsl#L29)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampColorSampler                |                                                           [Lighting.hlsl:708](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L708)                                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampColorSampler                |                                          [ViewAtmosphere/Composite.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Composite.cs.hlsl#L4)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   SampDiffuse                  |                                                        [DistantTree.hlsl:161](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L161)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                                           [Particle.hlsl:367](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L367)                                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                                   [RealRain/Curtains.hlsl:70](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L70)                                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                               [RealRain/DropSkyLight.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/DropSkyLight.hlsl#L20)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                                    [RealRain/Layers.hlsl:167](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L167)                                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ShadowmapSampler                |                                     [ISVolumetricLightingAccumulateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L7)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               SnowLightingSampler              |                                     [PhysicalSnow/PhysicalSnowShared.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L10)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                                         [ISBasicCopy.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBasicCopy.hlsl#L11)                                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                                        [ISDownsample.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L13)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |  [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:154](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L154)  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               SpawnHeightSampler               |           [ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli#L10)           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                                      [ISDoubleVision.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L12)                                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                                               [ISMap.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISMap.hlsl#L11)                                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                                        [ISRefraction.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L14)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SurveySampler                 |                                         [PhysicalSnow/ElevatedSurvey.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L60)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                TintMask0Sampler                |                                                        [ISAlphaBlend.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L11)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 VLSourceSampler                |                              [ISCompositeLensFlareVolumetricLighting.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L21)                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   WrapSampler                  |                                     [PhysicalSky/CloudCrossSection.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L9)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   WrapSampler                  |                                             [PhysicalSky/StormNdf.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L10)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   WrapSampler                  |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L23)                                 | P+V+VR|                                                                                |
|   s0   |       |           `SamplerComparisonState`           |                comparisonSampler               |                                          [Skylighting/UpdateProbesCS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L33)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               currentFrameSampler              |                                                        [ISTemporalAA.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L25)                                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 defaultSampler                 |                                   [Effects11/RaymarchVolumetricRaysPS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/RaymarchVolumetricRaysPS.hlsl#L7)                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  linearSampler                 |                                               [PostProcessing/copy.ps.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/copy.ps.hlsl#L6)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               linear\_wrap\_sampler              |                                [DynamicCubemaps/SpecularIrradianceCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/SpecularIrradianceCS.hlsl#L24)                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   sampleType                   |                                                 [VR/InSceneOverlay.ps.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/InSceneOverlay.ps.hlsl#L5)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                samplerPointClamp               |                                               [ScreenSpaceGI/common.hlsli:75](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/common.hlsli#L75)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              snowAlphaSpecSampler              |                                                         [ISDebugSnow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDebugSnow.hlsl#L11)                                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                           [ISSAOBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOBlur.hlsl#L12)                                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                      [ISSAOComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L17)                                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                         [ISSAOMinify.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOMinify.hlsl#L12)                                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                      [ISSILComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSILComposite.hlsl#L12)                                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                         [ISUpsampleDynamicResolution.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISUpsampleDynamicResolution.hlsl#L11)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                        [ISWaterBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L18)                                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AdaptSampler                  |                                                               [ISHDR.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L19)                                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AvgLumSampler                 |                                                              [ISBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L14)                                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BlendSampler                  |                                                               [ISHDR.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L21)                                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                BloodAtlasSampler               |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:69](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L69)                                   | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BloomSampler                  |                              [PostProcessing/Composite/composite.ps.hlsl:202](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L202)                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 BlurredSampler                 |                                                      [ISDepthOfField.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L33)                                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BorderSampler                 |                               [PostProcessing/LensFlare/lensflare.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L11)                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BorderSampler                 |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L28)                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  ClampSampler                  |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L10)                                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  ColorSampler                  |                                             [ISReflectionsRayTracing.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L26)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  DepthSampler                  |                                                          [ISWorldMap.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L14)                                                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 DiffuseSampler                 |                                                 [ISLightingComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L12)                                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  FieldSampler                  |                             [SnowDeformation/SnowDeformationUpdateCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationUpdateCS.hlsl#L15)                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               HeightMap02Sampler               |                                                 [ISWaterDisplacement.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L51)                                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               IndLightingSampler               |                                                      [ISSILComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSILComposite.hlsl#L13)                                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 LFSourceSampler                |                              [ISCompositeLensFlareVolumetricLighting.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L22)                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  MirrorSampler                 |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L48)                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 PaletteSampler                 |  [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:155](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L155)  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                                          [ISVolumetricLightingBlurHCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L6)                                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                                          [ISVolumetricLightingBlurVCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L6)                                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                                         [UnderwaterFogToDepthOfField.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L26)                                         | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L23)                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              PreviousFrameSampler              |                                           [ISApplyVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L18)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           PreviousFrameSourceSampler           |                                                        [ISDownsample.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L14)                                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  RampsSampler                  |                                                       [ISIBLensFlare.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L13)                                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                RefractionSampler               |                                                              [Water.hlsl:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L370)                                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   SAOSampler                   |                                                      [ISSAOComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L18)                                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampBlendSampler                |                                                                [Sky.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L327)                                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 SampBloodAlpha                 |                                                       [BloodSplatter.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L54)                                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampGrayscaleTexture              |                                                           [Particle.hlsl:369](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L369)                                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                                             [Effect.hlsl:435](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L435)                                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                                            [Utility.hlsl:423](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L423)                                                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampShadowMaskSampler             |                                                           [RunGrass.hlsl:598](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L598)                                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               SampSkylightingWrap              |                                              [Common/GrassInstance.hlsli:165](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassInstance.hlsli#L165)                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                     SampSv                     |                                                 [PhysicalSky/Common.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L39)                                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           SampTerrainParallaxSampler           |                                                           [Lighting.hlsl:682](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L682)                                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                ShadowMapSampler                |                                                [ISVolumetricLighting.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L12)                                                | P+V+VR|                                                                                |
|   s1   |       |           `SamplerComparisonState`           |                  ShadowSampler                 |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L2)                  | P+V+VR|                                                                                |
|   s1   |       |           `SamplerComparisonState`           |                  ShadowSampler                 |                                    [ViewAtmosphere/LightScattering.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L9)                                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               ShadowmapVLSampler               |                                     [ISVolumetricLightingAccumulateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L8)                                     | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SnowAtlasSampler                |                                     [PhysicalSnow/PhysicalSnowShared.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L11)                                     | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                                      [ISDoubleVision.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L13)                                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                                        [ISRefraction.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L15)                                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                TintMask1Sampler                |                                                        [ISAlphaBlend.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L12)                                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                WaterMaskSampler                |                                                  [ISApplyReflections.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L15)                                                  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               WaterRippleSampler               |                      [ScreenSpacePhysicalParticles/Core/WaterRipples.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/WaterRipples.hlsli#L7)                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 historySampler                 |                                                        [ISTemporalAA.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L26)                                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               samplerLinearClamp               |                                               [ScreenSpaceGI/common.hlsli:76](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/common.hlsli#L76)                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  sceneSampler                  |                                                         [ISDebugSnow.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDebugSnow.hlsl#L12)                                                         | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               uintStencilSampler               |                                                       [ISSimpleColor.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L18)                                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               waterHistorySampler              |                                                        [ISWaterBlend.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L19)                                                        | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SSRReflectionSampler              |                                                              [Water.hlsl:379](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L379)                                                              | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SampProjDetailSampler             |                                                           [Lighting.hlsl:751](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L751)                                                           | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |                TintMask10Sampler               |                                                        [ISAlphaBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L21)                                                        | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |             RawSSRReflectionSampler            |                                                              [Water.hlsl:380](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L380)                                                              | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |       SampCharacterLightProjNoiseSampler       |                                                           [Lighting.hlsl:754](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L754)                                                           | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |                TintMask11Sampler               |                                                        [ISAlphaBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L22)                                                        | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |         PhysicalBloodLinearClampSampler        |                                           [PhysicalBlood/WaterBlood.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBlood.hlsli#L14)                                           | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |     SampRimSoftLightWorldMapOverlaySampler     |                                                           [Lighting.hlsl:755](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L755)                                                           | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |                TintMask12Sampler               |                                                        [ISAlphaBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L23)                                                        | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |                    ApSampler                   |                                                              [Water.hlsl:382](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L382)                                                              | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |         SampWorldMapOverlaySnowSampler         |                                                           [Lighting.hlsl:758](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L758)                                                           | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |                TintMask13Sampler               |                                                        [ISAlphaBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L24)                                                        | P+V+VR|                                                                                |
|   s14  |       |           `SamplerComparisonState`           |                ComparisonSampler               |                                              [LODShadows/LODShadows.hlsli:99](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L99)                                              | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |                 ResponseSampler                |                                             [Common/GrassWindSpring.hlsli:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassWindSpring.hlsli#L73)                                             | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |                 ResponseSampler                |                                              [Common/TreeWindSpring.hlsli:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TreeWindSpring.hlsli#L53)                                              | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |              SampShadowMaskSampler             |                                                        [DistantTree.hlsl:163](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L163)                                                        | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |                TintMask14Sampler               |                                                        [ISAlphaBlend.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L25)                                                        | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |               DeformationSampler               |                                 [GrassCollision/GrassCollisionField.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/GrassCollisionField.hlsli#L10)                                 | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |                  DetailSampler                 |                                                          [Skin/Skin.hlsli:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skin/Skin.hlsli#L41)                                                          | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |             SampLandLodNoiseSampler            |                                                           [Lighting.hlsl:764](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L764)                                                           | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |                TintMask15Sampler               |                                                        [ISAlphaBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L26)                                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                   AvgSampler                   |                                                               [ISHDR.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L23)                                                               | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                                                      [ISDepthOfField.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L34)                                                      | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                                             [ISReflectionsRayTracing.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L27)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               DisplacementSampler              |                                                              [Water.hlsl:371](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L371)                                                              | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |            InverseRepartitionSampler           |                                     [ISVolumetricLightingAccumulateCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L9)                                     | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                MainBufferSampler               |                                                  [ISApplyReflections.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L16)                                                  | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  MasksSampler                  |                                                       [ISIBLensFlare.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L14)                                                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              MotionVectorsSampler              |                                                        [ISDownsample.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L15)                                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                     STWrap                     |                                          [PhysicalSnow/SnowTransport.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowTransport.hlsli#L9)                                          | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampDepthSampler                |                                                            [Utility.hlsl:424](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L424)                                                            | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SampFlareColor                 |                                                       [BloodSplatter.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L55)                                                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                    SampNoise                   |                                                 [PhysicalSky/Common.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L30)                                                 | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              SampNoiseGradSampler              |                                                                [Sky.hlsl:328](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L328)                                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNoiseSampler                |                                                             [Effect.hlsl:436](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L436)                                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNormalSampler               |                                                           [RunGrass.hlsl:600](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L600)                                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |        SampPrecipitationOcclusionTexture       |                                                           [Particle.hlsl:372](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L372)                                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               SampSpecularSampler              |                                                           [Lighting.hlsl:713](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L713)                                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SpecularSampler                |                                                 [ISLightingComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L13)                                                 | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 TileableSampler                |                                          [PhysicalSky/Volumetrics.cs.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L47)                                          | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                TintMask2Sampler                |                                                        [ISAlphaBlend.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L13)                                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                    VLSampler                   |                                           [ISApplyVolumetricLighting.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L19)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  depthSampler                  |                                                      [ISSAOComposite.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L19)                                                      | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               motionBufferSampler              |                                                        [ISWaterBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L20)                                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 velocitySampler                |                                                        [ISTemporalAA.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L27)                                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  AlphaSampler                  |                                             [ISReflectionsRayTracing.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L28)                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 AvgDepthSampler                |                                                      [ISDepthOfField.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L35)                                                      | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 CubeMapSampler                 |                                                              [Water.hlsl:372](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L372)                                                              | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  NoiseSampler                  |                                    [ISVolumetricLightingAccumulateCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L10)                                    | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              NormalsSSRMaskSampler             |                                                      [ISSAOComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L20)                                                      | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               RepartitionSampler               |                                           [ISApplyVolumetricLighting.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L20)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                   SAOSampler                   |                                                 [ISLightingComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L14)                                                 | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampDepthSampler                |                                                             [Effect.hlsl:437](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L437)                                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  SampFlareHDR                  |                                                       [BloodSplatter.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L56)                                                       | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |             SampProjDiffuseSampler             |                                                           [Lighting.hlsl:721](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L721)                                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampRMAOSSampler                |                                                           [RunGrass.hlsl:601](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L601)                                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              SampShadowMapSampler              |                                                            [Utility.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L425)                                                            | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 SampTintSampler                |                                                           [Lighting.hlsl:716](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L716)                                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                     SampTr                     |                                                 [PhysicalSky/Common.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L34)                                                 | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               SampUnderwaterMask               |                                                           [Particle.hlsl:373](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L373)                                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               SampUnderwaterMask               |                                                   [RealRain/Curtains.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L71)                                                   | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               SampUnderwaterMask               |                                                    [RealRain/Layers.hlsl:168](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L168)                                                    | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                TintMask3Sampler                |                                                        [ISAlphaBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L14)                                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               depthBufferSampler               |                                                        [ISWaterBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L21)                                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  depthSampler                  |                                                        [ISTemporalAA.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L28)                                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   FogSampler                   |                                                 [ISLightingComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L15)                                                 | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   MaskSampler                  |                                                      [ISDepthOfField.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L36)                                                      | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |             NoiseGradSamplerSampler            |                                           [ISApplyVolumetricLighting.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L21)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                Normals01Sampler                |                                                              [Water.hlsl:373](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L373)                                                              | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                  SampCurtains                  |                                                   [RealRain/Curtains.hlsl:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L72)                                                   | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                SampDetailSampler               |                                                           [Lighting.hlsl:717](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L717)                                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                 SampEnvSampler                 |                                                           [Lighting.hlsl:725](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L725)                                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                                             [Effect.hlsl:438](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L438)                                                             | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |               SampParallaxSampler              |                                                           [Lighting.hlsl:730](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L730)                                                           | P+V+VR|                                                                                |
|   s4   |       |           `SamplerComparisonState`           |            SampShadowMapSamplerComp            |                                                            [Utility.hlsl:426](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L426)                                                            | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                 SampShellFields                |                                                    [RealRain/Layers.hlsl:181](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L181)                                                    | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampSubsurfaceSampler             |                                                           [RunGrass.hlsl:602](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L602)                                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                TintMask4Sampler                |                                                        [ISAlphaBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L15)                                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   maskSampler                  |                                                        [ISTemporalAA.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L29)                                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                waterMaskSampler                |                                                        [ISWaterBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L22)                                                        | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                DirDiffuseSampler               |                                                 [ISLightingComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L16)                                                 | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |              MotionVectorsSampler              |                                           [ISApplyVolumetricLighting.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L22)                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                Normals02Sampler                |                                                              [Water.hlsl:374](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L374)                                                              | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                SSPPForceSampler                |              [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L13)              | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampEnvMaskSampler               |                                                           [Lighting.hlsl:726](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L726)                                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                 SampFuzzSampler                |                                                           [RunGrass.hlsl:603](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L603)                                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                SampRMAOSSampler                |                                                           [Lighting.hlsl:733](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L733)                                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampStencilSampler               |                                                            [Utility.hlsl:427](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L427)                                                            | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                TintMask5Sampler                |                                                        [ISAlphaBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L16)                                                        | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                  alphaSampler                  |                                                        [ISTemporalAA.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L30)                                                        | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |               DirSpecularSampler               |                                                 [ISLightingComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L17)                                                 | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                Normals03Sampler                |                                                              [Water.hlsl:375](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L375)                                                              | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |              PreviousDepthSampler              |                                           [ISApplyVolumetricLighting.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L23)                                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                SSRSourceSampler                |                                                      [ISSAOComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L21)                                                      | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |               SampEmissiveSampler              |                                                           [RunGrass.hlsl:604](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L604)                                                           | P+V+VR|                                                                                |
|   s6   |       |           `SamplerComparisonState`           |          SampFocusShadowMapSamplerComp         |                                                            [Utility.hlsl:428](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L428)                                                            | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                 SampGlowSampler                |                                                           [Lighting.hlsl:736](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L736)                                                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                TintMask6Sampler                |                                                        [ISAlphaBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L17)                                                        | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                  DepthSampler                  |                                                              [Water.hlsl:376](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L376)                                                              | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                                            [Utility.hlsl:429](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L429)                                                            | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                ShadowMaskSampler               |                                                 [ISLightingComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L18)                                                 | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                TerrainVTSampler                |                       [ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli#L25)                       | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                TintMask7Sampler                |                                                        [ISAlphaBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L18)                                                        | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                 FlowMapSampler                 |                                                              [Water.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L377)                                                              | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                SampLayerSampler                |                                                           [Lighting.hlsl:743](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L743)                                                           | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |              SampProjNormalSampler             |                                                           [Lighting.hlsl:745](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L745)                                                           | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                TintMask8Sampler                |                                                        [ISAlphaBlend.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L19)                                                        | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              FlowMapNormalsSampler             |                                                              [Water.hlsl:378](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L378)                                                              | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              SampBackLightSampler              |                                                           [Lighting.hlsl:748](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L748)                                                           | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                SampColorSampler                |                                                      [ISSAOComposite.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L52)                                                      | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                TintMask9Sampler                |                                                        [ISAlphaBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L20)                                                        | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<SSPPEmitterHandle>`    |              ActiveEmitterHandles              |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L3)            | P+V+VR|         [Unmatched](#hlsl-ssppemitterhandle-particleemittercommonhlsli)        |
|   t0   |       |              `Texture2D<float4>`             |                    AlbedoTex                   |                                                 [ISLightingComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L20)                                                 | P+V+VR|                                                                                |
|   t0   |       |           `StructuredBuffer<uint3>`          |                  ApertureCells                 |                                       [InteriorSun/PhysicalOpenings.hlsl:372](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L372)                                       | P+V+VR|                                                                                |
|   t0   |       |                   `Buffer`                   |                  AreaArguments                 |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L1)                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     BaseTex                    |                                   [GrassOptimizations/DetectComplexCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/DetectComplexCS.hlsl#L1)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |              BlurredShadowTexture              |                                      [Effects11/ApplyVolumetricRaysPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ApplyVolumetricRaysPS.hlsl#L5)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                CascadeVelocity0                |                [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L5)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                   CloudHeight                  |                                           [PhysicalSky/CloudBoundary.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L24)                                           | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<BoundingBoxPacked>`    |             CollisionBoundingBoxes             |                                    [GrassCollision/CollisionUpdateCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L29)                                    | P+V+VR|           [Unmatched](#hlsl-boundingboxpacked-collisionupdatecshlsl)           |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                             [SubsurfaceScattering/DiffuseExtractionCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L3)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L3)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                                                    [VR/StereoBlendCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/StereoBlendCS.hlsl#L18)                                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                                                  [VR/VRPostProcessCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L14)                                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   CurrentTex                   |                  [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L17)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Depth                     |                                        [LightLimitFix/ShadowDemandCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L24)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Depth                     |                                  [LightLimitFix/ShadowDepthPyramidCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthPyramidCS.hlsl#L14)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Depth                     |                         [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L13)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                     DepthIn                    |                                            [Upscaling/ClearHMDMaskCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/ClearHMDMaskCS.hlsl#L18)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                           [ISApplyVolumetricLighting.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L25)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                        [ISSAOCameraZ.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOCameraZ.hlsl#L15)                                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                       [ISSimpleColor.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L20)                                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                [ISVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L14)                                                | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                    DepthTex                    |                                                           [LensFlare.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LensFlare.hlsl#L35)                                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                    [ReverseZ/OccluderDepthDownscalePS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderDepthDownscalePS.hlsl#L6)                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                      [DynamicCubemaps/CaptureCommon.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L27)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                             [PostProcessing/Border/border\_clear\_mv.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border_clear_mv.cs.hlsl#L5)                             | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                  DepthTexture                  |                                   [ScreenSpaceShadows/LocalContactCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L26)                                   | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                  DepthTexture                  |                                       [ScreenSpaceShadows/RaymarchCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/RaymarchCS.hlsl#L11)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                      [Upscaling/CameraMotionVectorsPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CameraMotionVectorsPS.hlsl#L4)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                [VRStereoOptimizations/DepthScatterCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/DepthScatterCS.hlsl#L12)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L28)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                     [VRStereoOptimizations/StencilCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/StencilCS.hlsl#L17)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Diffuse                    |                                            [InteriorSun/OpeningShell.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/OpeningShell.hlsl#L27)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Diffuse                    |                                                   [LODShadows/Caster.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L49)                                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Diffuse                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:102](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L102)                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 DisplaceMapTex                 |                                                 [ISWaterDisplacement.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L64)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                DisplaySamplerTex               |                                                 [ISWaterDisplacement.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L66)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |             DownScaledBlurredHDRTex            |                                                       [ISIBLensFlare.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L16)                                                       | P+V+VR|                                                                                |
|   t0   |       |    `StructuredBuffer<SSPPEmitterCommand>`    |                 EmitterCommands                |           [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl#L3)           | P+V+VR|        [Unmatched](#hlsl-ssppemittercommand-particleemittercommonhlsli)        |
|   t0   |       |              `Texture2D<float>`              |                  EntryTexture                  |                                            [InteriorSun/WindowShadow.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/WindowShadow.hlsl#L12)                                            | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                EnvCaptureTexture               |                                       [DynamicCubemaps/InferCubemapCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/InferCubemapCS.hlsl#L5)                                       | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                   EnvTexture                   |                                                     [IBL/DiffuseIBLCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/DiffuseIBLCS.hlsl#L7)                                                     | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleExitEvent>`  |                     Events                     |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L12)                                 | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleExitEvent>`  |                     Events                     |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:164](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L164)                    | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleExitEvent>`  |                   ExitEvents                   |                              [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L5)                              | P+V+VR|          [Unmatched](#hlsl-ssppparticleexitevent-particlecommonhlsli)          |
|   t0   |       |   `StructuredBuffer<SSPPParticleExitEvent>`  |                   ExitEvents                   |            [ScreenSpacePhysicalParticles/Core/ParticleEventConsumerCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEventConsumerCS.hlsl#L3)            | P+V+VR|                                                                                |
|   t0   |       |         `StructuredBuffer<Exchange>`         |                      Field                     |                                    [PhysicalSnow/SnowRedistribution.hlsl:358](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L358)                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                      Field                     |                                             [SnowDeformation/Common.hlsli:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L57)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                      Field                     |                               [SnowDeformation/SnowDeformationProbeCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationProbeCS.hlsl#L5)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   FlowmapTex                   |                                                         [ISWaterFlow.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterFlow.hlsl#L13)                                                         | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<SSPPBurstRequest>`     |                  FrameRequests                 |                 [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L8)                 | P+V+VR|             [Unmatched](#hlsl-ssppburstrequest-particlecommonhlsli)            |
|   t0   |       |     `StructuredBuffer<SSPPBurstRequest>`     |                  FrameRequests                 |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L3)             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                   HeightInput                  |                                             [PhysicalSky/LocalNdf.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L14)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 HeightMap01Tex                 |                                                 [ISWaterDisplacement.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L61)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  HeightMapTex                  |                                                 [ISWaterDisplacement.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L68)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Image2D                    |                                                   [TexturePreview.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TexturePreview.cs.hlsl#L14)                                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                              [ISBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L16)                                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                              [ISCopy.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCopy.hlsl#L18)                                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                      [ISDepthOfField.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L38)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                      [ISFullScreenVR.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISFullScreenVR.hlsl#L13)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                               [ISHDR.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L25)                                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                          [ISLocalMap.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLocalMap.hlsl#L14)                                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                        [ISRadialBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRadialBlur.hlsl#L14)                                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                          [ISWorldMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L16)                                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                                          [ISVolumetricLightingBlurHCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L3)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                                          [ISVolumetricLightingBlurVCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L3)                                          | P+V+VR|                                                                                |
|   t0   |       |         `StructuredBuffer<RayInput>`         |                    InputRays                   |                         [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L30)                         | P+V+VR|                     [Unmatched](#hlsl-rayinput-tracecshlsl)                    |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |                 InputReferences                |        [ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl#L3)        | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |                 InputReferences                |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L4)                  | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |                 InputReferences                |               [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L6)               | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |                 InputRouteArena                |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L3)                | P+V+VR|                                                                                |
|   t0   |       |       `StructuredBuffer<SnowTerminal>`       |                    InputSnow                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L10)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                                       [Effects11/BlurVolumetricRaysCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/BlurVolumetricRaysCS.hlsl#L3)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                                                [Menu/BackgroundBlur.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlur.hlsli#L13)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                                      [PostProcessing/Border/border.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L5)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                                       [PostProcessing/Camera/camera.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Camera/camera.hlsli#L14)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                                [PostProcessing/LensFlare/lensflare.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L9)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L25)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                                  [Upscaling/CopyDepthToSharedBufferPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CopyDepthToSharedBufferPS.hlsl#L5)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  InputTexture                  |                                       [VolumetricShadows/BlurShadowCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VolumetricShadows/BlurShadowCS.hlsl#L5)                                       | P+V+VR|                                                                                |
|   t0   |       |                   `Buffer`                   |                    Instances                   |                                  [GrassOptimizations/GrassCullingCS.hlsl:121](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L121)                                  | P+V+VR|                                                                                |
|   t0   |       |         `StructuredBuffer<Instance>`         |                    Instances                   |                                              [ReverseZ/OccluderBoxVS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderBoxVS.hlsl#L12)                                              | P+V+VR|                  [Unmatched](#hlsl-instance-occluderboxvshlsl)                 |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |               LifecycleIndexArena              |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L3)                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                 LightScattering                |                      [ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L1)                      | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                MainDepthTexture                |                                           [TerrainBlending/DepthBlend.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainBlending/DepthBlend.hlsl#L7)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  Masks2Texture                 |                            [Upscaling/NeuralRendering/CategoryMaskCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/CategoryMaskCS.hlsl#L15)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                  MediumHistory                 |                                   [ViewAtmosphere/LightScattering.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L10)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                  MediumSource                  |                                          [ViewAtmosphere/Integrate.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Integrate.cs.hlsl#L8)                                          | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<uint>`              |                   ModeTexture                  |                                [VRStereoOptimizations/StencilWritePS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/StencilWritePS.hlsl#L17)                                | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<uint>`              |                   ModeTexture                  |                             [VRStereoOptimizations/UnrepairableMaskCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/UnrepairableMaskCS.hlsl#L8)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                   MotionInput                  |                             [Upscaling/NeuralRendering/MotionOffsetCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/MotionOffsetCS.hlsl#L1)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                     Noise0                     |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L24)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                     Noise0                     |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L19)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Noise0                     |                                          [PhysicalSky/NdfGenerate.cs.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L40)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   NoiseMapTex                  |                                                             [ISNoise.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISNoise.hlsl#L41)                                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    NormalTex                   |                                             [ISReflectionsRayTracing.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L30)                                             | P+V+VR|                                                                                |
|   t0   |       |               `Texture3D<uint>`              |                    Occupancy                   |                      [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L48)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    OldGround                   |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L48)               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    Original                    |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L11)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   OriginalTex                  |                                                               [ISExp.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISExp.hlsl#L13)                                                               | P+V+VR|                                                                                |
|   t0   |       |  `StructuredBuffer<PhysicalBloodOwnedSplat>` |                   OwnedSplats                  |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L94)                                   | P+V+VR|       [Unmatched](#hlsl-physicalbloodownedsplat-physicalbloodcommonhlsli)      |
|   t0   |       |  `StructuredBuffer<PhysicalBloodOwnedSplat>` |                   OwnedSplats                  |                            [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L7)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                     Pattern                    |                                              [PhysicalSky/StormNdf.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L5)                                              | P+V+VR|                                                                                |
|   t0   |       |   `StructuredBuffer<SSPPParticleReference>`  |              PersistentInputArena              |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L20)      | P+V+VR|          [Unmatched](#hlsl-ssppparticlereference-particlecommonhlsli)          |
|   t0   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:97](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L97)                                   | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L59)                                 | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:105](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L105)                                    | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                      [ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl#L5)                      | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L62)   | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                    Positions                   |            [ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl#L3)            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                 PreviousDensity                |                                           [PhysicalBlood/WaterBloodCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L4)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                PreviousResponse                |                                                     [TreeWindSpringCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWindSpringCS.hlsl#L9)                                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                PreviousResponse                |                                             [Common/GrassWindSpring.hlsli:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassWindSpring.hlsli#L68)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   ProxyInput                   |                                [Upscaling/NeuralRendering/GainReuseCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L5)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   ProxyInput                   |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L14)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    RainLayer                   |                                            [Upscaling/CompositeRainCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CompositeRainCS.hlsl#L5)                                            | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                      Rays                      |                                [PostProcessing/PhysicalLensFlare/beam.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L5)                                | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                      Rays                      |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L2)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   RaysTexture                  |                                                 [Effects11/SunRaysPS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/SunRaysPS.hlsl#L19)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ReflectionTex                 |                                                              [Water.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L385)                                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                RefractionNormals               |                                  [Upscaling/DepthRefractionUpscalePS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L18)                                  | P+V+VR|                                                                                |
|   t0   |       |      `StructuredBuffer<SSPPRenderClass>`     |                  RenderClasses                 |                    [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L10)                    | P+V+VR|             [Unmatched](#hlsl-sspprenderclass-particlecommonhlsli)             |
|   t0   |       |           `StructuredBuffer<uint>`           |                 RequestedPlans                 |                         [PostProcessing/PhysicalLensFlare/planning.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L7)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Roof                      |                                         [PhysicalSnow/ElevatedSurvey.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L54)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Roof                      |                                    [PhysicalSnow/SnowRedistribution.hlsl:146](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L146)                                    | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<SSPPBurstRequest>`     |               SSPPNewbornRequests              |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L11)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                                  [ISApplyReflections.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L18)                                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L10)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |              [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L3)              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |                          [PostProcessing/PhysicalLensImaging/image.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L1)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   SceneDepth                   |                                            [Effects11/StandardDepthCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/StandardDepthCS.hlsl#L1)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   SceneDepth                   |                                            [LODShadows/FilterMask.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L10)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   SceneDepth                   |                                                 [VR/DynamicNearClipCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/DynamicNearClipCS.hlsl#L3)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                SceneDepthTexture               |                                   [VRStereoOptimizations/DepthFillPS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/DepthFillPS.hlsl#L15)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SceneTex                    |                                              [HDRDisplay/HDROutputCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/HDROutputCS.hlsl#L11)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SceneTex                    |                                               [Screenshot/CompositeCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Screenshot/CompositeCS.hlsl#L1)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SnowAtlas                   |                                     [PhysicalSnow/PhysicalSnowShared.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L12)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Source                     |                                  [ExtendedMaterials/HeightPyramid.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/HeightPyramid.cs.hlsl#L26)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                     Source                     |                                [SnowDeformation/SnowDeformationCopyCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationCopyCS.hlsl#L6)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Source                     |                                                 [Upscaling/RCAS/RCAS.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/RCAS/RCAS.hlsl#L37)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                SourceAdjustment                |                                   [PhysicalSky/CloudNoiseGenerate.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudNoiseGenerate.cs.hlsl#L27)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   SourceDepth                  |                             [Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl#L1)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  SourceHeight                  |               [ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl#L1)               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                                         [ISBasicCopy.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBasicCopy.hlsl#L13)                                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                                        [ISDownsample.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L17)                                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                         [UnderwaterFogToDepthOfField.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L28)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                   [Upscaling/PerfMode/BoxDownscalePS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/PerfMode/BoxDownscalePS.hlsl#L14)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                     [Upscaling/PerfMode/MenuBGBlitPS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/PerfMode/MenuBGBlitPS.hlsl#L20)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                                        [Effects11/AdaptationSunMaskPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/AdaptationSunMaskPS.hlsl#L1)                                        | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  SourceTexture                 |                                                     [Effects11/CopyPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/CopyPS.hlsl#L1)                                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                                               [Effects11/DownsamplePS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/DownsamplePS.hlsl#L1)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  SourceTexture                 |                                         [Effects11/EyeCropCopyDepthPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyDepthPS.hlsl#L1)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                                              [Effects11/EyeCropCopyPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyPS.hlsl#L1)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |  [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:151](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L151)  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    SpdSource                   |                                                      [Common/HiZ/SPD.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L48)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                 SpecularTexture                |                                                 [DeferredCompositeCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L15)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                                      [ISDoubleVision.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L15)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                                               [ISMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISMap.hlsl#L13)                                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                                        [ISRefraction.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L17)                                                        | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                    SrcDepth                    |                                                [Common/HiZ/GrassHiZCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L4)                                                | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                 SrcDepthTexture                |                                     [ScreenSpaceShadows/StereoSyncCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/StereoSyncCS.hlsl#L24)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     SrcTex                     |                             [Upscaling/FoveatedRender/SubrectBlendCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectBlendCS.hlsl#L22)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     SrcTex                     |                           [Upscaling/FoveatedRender/SubrectStretchCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectStretchCS.hlsl#L24)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   StaticDepth                  |                                       [LightLimitFix/ShadowDepthCopy.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthCopy.hlsl#L10)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                     TAAMask                    |                                          [Upscaling/EncodeTexturesCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L10)                                          | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   TailSources                  |               [PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L3)               | P+V+VR|                                                                                |
|   t0   |       |       `StructuredBuffer<SnowTerminal>`       |                  TerminalSnow                  |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:103](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L103)                                    | P+V+VR|                [Unmatched](#hlsl-snowterminal-snowterminalhlsli)               |
|   t0   |       |              `Texture2D<float2>`             |                 TexApertureBase                |                             [PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L3)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                             [Effect.hlsl:440](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L440)                                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                           [RunGrass.hlsl:607](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L607)                                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                                [Sky.hlsl:330](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L330)                                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                            [Utility.hlsl:431](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L431)                                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TexBloodColor                 |                                                       [BloodSplatter.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L58)                                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexCloudHeight                 |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L12)                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                                    [PostProcessing/CODBloom/bloom.ps.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/CODBloom/bloom.ps.hlsl#L16)                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                             [PostProcessing/ColorGrading/colorgrading.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L7)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                               [PostProcessing/Composite/composite.ps.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L29)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                                          [PostProcessing/DoF/dof.cs.hlsl:131](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L131)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                   [PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L15)                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L43)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L15)                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                           [PostProcessing/PhysicalGlare/threshold.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L18)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                                  [PostProcessing/Vignette/vignette.ps.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Vignette/vignette.ps.hlsl#L4)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexColorSampler                |                                                           [Lighting.hlsl:809](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L809)                                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                   TexComplexA                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L31)                           | P+V+VR|                                                                                |
|   t0   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                    TexDepth                    |                              [ExtendedMaterials/TerrainVTFeedback.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/TerrainVTFeedback.cs.hlsl#L17)                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    TexDepth                    |                                          [PhysicalSky/ShadowAccum.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ShadowAccum.cs.hlsl#L23)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                 TexDiffraction                 |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L22)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexDiffuse                   |                                                        [DistantTree.hlsl:165](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L165)                                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    TexHeight                   |                                       [TerrainShadows/ShadowUpdate.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainShadows/ShadowUpdate.cs.hlsl#L1)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TexHorizontal                 |                [PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L12)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                    TexIFFT\_R                   |                                 [PostProcessing/PhysicalGlare/pack.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/pack.cs.hlsl#L3)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                    TexInput                    |                                 [PostProcessing/PhysicalGlare/fft.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/fft.cs.hlsl#L14)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexScene                    |                           [PostProcessing/PhysicalGlare/composite.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L21)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_R                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L11)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                TexSourceTexture                |                                                           [Particle.hlsl:376](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L376)                                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexVelocity                  |              [PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L12)              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexVertical                  |                [PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L13)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TintMask0Tex                  |                                                        [ISAlphaBlend.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L28)                                                        | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   TracedRays                   |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L39)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 UnderwaterMask                 |                                   [Upscaling/UnderwaterMaskUpscalePS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/UnderwaterMaskUpscalePS.hlsl#L17)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                    VBufferA                    |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L3)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   VLSourceTex                  |                              [ISCompositeLensFlareVolumetricLighting.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L24)                              | P+V+VR|                                                                                |
|   t0   |       |           `StructuredBuffer<uint>`           |                   VisibleIDs                   |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L21)                   | P+V+VR|                                                                                |
|   t0   |       |           `StructuredBuffer<uint>`           |                   VisibleIDs                   |     [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L9)     | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<uint>`              |                     Warped                     |                                       [LightLimitFix/ShadowDepthWarp.hlsl:85](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthWarp.hlsl#L85)                                       | P+V+VR|                                                                                |
|   t0   |       |       `StructuredBuffer<WaterSurface>`       |                  WaterSurfaces                 |              [ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl#L63)              | P+V+VR|          [Unmatched](#hlsl-watersurface-orthographicheightcapturehlsl)         |
|   t0   |       |        `StructuredBuffer<ClusterAABB>`       |                    clusters                    |                                      [LightLimitFix/ClusterCullingCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L14)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 currentFrameTex                |                                                        [ISTemporalAA.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L18)                                                        | P+V+VR|                                                                                |
|   t0   |       |                 `TextureCube`                |                  inputTexture                  |                                [DynamicCubemaps/SpecularIrradianceCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/SpecularIrradianceCS.hlsl#L21)                                | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  shaderTexture                 |                                                 [VR/InSceneOverlay.ps.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/InSceneOverlay.ps.hlsl#L4)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                snowAlphaSpecTex                |                                                         [ISDebugSnow.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDebugSnow.hlsl#L14)                                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                           [ISSAOBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOBlur.hlsl#L14)                                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                      [ISSAOComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L23)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                         [ISSAOMinify.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOMinify.hlsl#L14)                                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                      [ISSILComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSILComposite.hlsl#L15)                                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                         [ISUpsampleDynamicResolution.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISUpsampleDynamicResolution.hlsl#L13)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                        [ISWaterBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L24)                                                        | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                                               [ScreenSpaceGI/blur.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L12)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    srcDepth                    |                                          [ScreenSpaceGI/reproject.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L18)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    srcDepth                    |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L17)                                         | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                                            [ScreenSpaceGI/upsample.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L6)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<half4>`              |                   srcDiffuse                   |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L12)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   srcNDCDepth                  |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L18)                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                                     [ScreenSpaceGI/prefilterNormal.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterNormal.cs.hlsl#L4)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L18)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 srcWorkingDepth                |                                                 [ScreenSpaceGI/gi.cs.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L38)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     texSrc                     |                                               [PostProcessing/copy.ps.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/copy.ps.hlsl#L5)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    Activity                    |                                             [SnowDeformation/Common.hlsli:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L58)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AdaptTex                    |                                                               [ISHDR.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L27)                                                               | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<float>`          |                AdaptedLuminance                |                                                 [Upscaling/RCAS/RCAS.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/RCAS/RCAS.hlsl#L38)                                                 | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |            [ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl#L4)            | P+V+VR|                                                                                |
|   t1   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |                    Auxiliary                   |    [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L10)    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AvgLumTex                   |                                                              [ISBlur.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L17)                                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   BackHeight                   |                                              [PhysicalSky/StormNdf.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L6)                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    BlendTex                    |                                                               [ISHDR.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L29)                                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                BloodDiffuseAtlas               |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:65](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L65)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   BlueViolet                   |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L2)                     | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   BlueViolet                   |                          [PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L3)                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   BlurredTex                   |                                                      [ISDepthOfField.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L39)                                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture3D<float4>`             |                CascadeVelocity1                |                [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L6)                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float3>`             |                  CloudModeling                 |                                           [PhysicalSky/CloudBoundary.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L25)                                           | P+V+VR|                                                                                |
|   t1   |       |   `StructuredBuffer<CollisionShapePacked>`   |               CollisionInstances               |                                    [GrassCollision/CollisionUpdateCS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L39)                                    | P+V+VR|          [Unmatched](#hlsl-collisionshapepacked-collisionupdatecshlsl)         |
|   t1   |       |              `Texture2D<float4>`             |                    ColorTex                    |                                             [ISReflectionsRayTracing.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L31)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                                      [DynamicCubemaps/CaptureCommon.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L28)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                 ContactTexture                 |                                   [ScreenSpaceShadows/LocalContactCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L20)                                   | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint>`           |                    Counters                    |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L22)                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    DepthGrid                   |                                        [InteriorSun/PhysicalOpenings.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L18)                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthHistory                  |                                     [VRStereoOptimizations/StencilCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/StencilCS.hlsl#L20)                                     | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                          [ISWorldMap.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L17)                                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    DepthTex                    |                                         [UnderwaterFogToDepthOfField.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L29)                                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    DepthTex                    |                                  [Upscaling/DepthRefractionUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L19)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                          [ISVolumetricLightingBlurHCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L4)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                          [ISVolumetricLightingBlurVCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L4)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                      [PostProcessing/Border/border.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L6)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  DepthTexture                  |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L4)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                                    [VR/StereoBlendCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/StereoBlendCS.hlsl#L19)                                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   DiffuseTex                   |                                                 [ISLightingComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L21)                                                 | P+V+VR|                                                                                |
|   t1   |       |     `StructuredBuffer<SSPPEmissionChunk>`    |                 EmissionChunks                 |                 [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L9)                 | P+V+VR|            [Unmatched](#hlsl-ssppemissionchunk-particlecommonhlsli)            |
|   t1   |       |    `StructuredBuffer<SSPPEmissionProfile>`   |                EmissionProfiles                |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L4)            | P+V+VR|        [Unmatched](#hlsl-ssppemissionprofile-particleemittercommonhlsli)       |
|   t1   |       |              `Texture2D<float4>`             |                  FlareTexture                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L26)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Flowmap                    |                                           [PhysicalBlood/WaterBloodCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L6)                                           | P+V+VR|                                                                                |
|   t1   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |              FreeRouteDescriptors              |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L4)                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  GroundHeight                  |                  [ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl#L2)                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 HeightMap02Tex                 |                                                 [ISWaterDisplacement.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L62)                                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   HistoryTex                   |                  [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L18)                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture3D<float4>`             |                     Image3D                    |                                                   [TexturePreview.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TexturePreview.cs.hlsl#L15)                                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 IndLightingTex                 |                                                      [ISSILComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSILComposite.hlsl#L16)                                                      | P+V+VR|                                                                                |
|   t1   |       |                   `Buffer`                   |                    InputArgs                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L11)                                 | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint>`           |                  InputCounters                 |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L5)                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    InputMask                   |                                            [LODShadows/FilterMask.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L11)                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   LFSourceTex                  |                              [ISCompositeLensFlareVolumetricLighting.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L25)                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                      Land                      |                                         [PhysicalSnow/ElevatedSurvey.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L55)                                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |               LinearDepthTexture               |                                       [Effects11/BlurVolumetricRaysCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/BlurVolumetricRaysCS.hlsl#L4)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    LowInput                    |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L15)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    Material                    |                      [PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L14)                      | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<uint>`              |                   ModeTexture                  |                                                  [VR/VRPostProcessCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L15)                                                  | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<uint>`              |                   ModeTexture                  |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L29)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ModelingInput                 |                                             [PhysicalSky/LocalNdf.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L15)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   NeuralInput                  |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L12)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  NeuralOutput                  |                                [Upscaling/NeuralRendering/GainReuseCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L6)                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                     Noise1                     |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L25)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                     Noise1                     |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L20)                                     | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Noise1                     |                                          [PhysicalSky/NdfGenerate.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L41)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                NormalsWaterMask                |                                          [Upscaling/EncodeTexturesCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L11)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                   OldOverhead                  |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L49)               | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint>`           |                 OwnedSplatState                |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:95](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L95)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 PaletteTexture                 |  [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L152)  | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint4>`          |                ParticleMetadata                |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L21)      | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint4>`          |                ParticleMetadata                |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L3)               | P+V+VR|                                                                                |
|   t1   |       |   `StructuredBuffer<SSPPParticleTemplate>`   |                ParticleTemplates               |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L4)             | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L4)                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    Previous                    |                         [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L14)                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               PreviousAdjustment               |                                   [PhysicalSky/CloudNoiseGenerate.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudNoiseGenerate.cs.hlsl#L28)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |             PreviousFrameSourceTex             |                                                        [ISDownsample.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L18)                                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                PreviousFrameTex                |                                           [ISApplyVolumetricLighting.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L26)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                PreviousVelocity                |                                                    [TreeWindSpringCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWindSpringCS.hlsl#L10)                                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                PreviousVelocity                |                                             [Common/GrassWindSpring.hlsli:69](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassWindSpring.hlsli#L69)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |               RainOcclusionHeight              |                              [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L6)                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    RampsTex                    |                                                       [ISIBLensFlare.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L17)                                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |              RaymarchDepthTexture              |                                      [Effects11/ApplyVolumetricRaysPS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ApplyVolumetricRaysPS.hlsl#L6)                                      | P+V+VR|                                                                                |
|   t1   |       |             `TextureCube<float4>`            |               ReflectionsTexture               |                                       [DynamicCubemaps/InferCubemapCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/InferCubemapCS.hlsl#L6)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  RefractionTex                 |                                                              [Water.hlsl:386](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L386)                                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                                      [ISSAOComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L24)                                                      | P+V+VR|                                                                                |
|   t1   |       |     `StructuredBuffer<SSPPEmissionChunk>`    |                SSPPNewbornChunks               |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L12)                  | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<uint>`              |                  ScatterDepth                  |                             [VRStereoOptimizations/UnrepairableMaskCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/UnrepairableMaskCS.hlsl#L9)                             | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<uint>`              |                 ScatterTexture                 |                                   [VRStereoOptimizations/DepthFillPS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/DepthFillPS.hlsl#L16)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                   SceneDepth                   |                                   [Upscaling/UnderwaterMaskUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/UnderwaterMaskUpscalePS.hlsl#L19)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ShadowMapTex                  |                                                [ISVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L15)                                                | P+V+VR|                                                                                |
|   t1   |       |   `StructuredBuffer<SSPPSimulationProfile>`  |               SimulationProfiles               |        [ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl#L4)        | P+V+VR|                                                                                |
|   t1   |       |   `StructuredBuffer<SSPPSimulationProfile>`  |               SimulationProfiles               |               [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L7)               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                 SnowMapTexture                 |                                           [SnowDeformation/Coverage.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Coverage.hlsli#L12)                                           | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                                [PostProcessing/PhysicalLensFlare/beam.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L9)                                | P+V+VR|                      [Unmatched](#hlsl-source-opticshlsli)                     |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L11)                           | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L3)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                                      [ISDoubleVision.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L16)                                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                                        [ISRefraction.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L18)                                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                   StaticDepth                  |                                       [LightLimitFix/ShadowDepthWarp.hlsl:86](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthWarp.hlsl#L86)                                       | P+V+VR|                                                                                |
|   t1   |       |    `StructuredBuffer<ActorSurfaceRecord>`    |                    Surfaces                    |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L15)                   | P+V+VR|          [Unmatched](#hlsl-actorsurfacerecord-actorsurfacerecordhlsli)         |
|   t1   |       |           `StructuredBuffer<uint>`           |                    TailTiles                   |               [PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L4)               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                     Terrain                    |                                    [PhysicalSnow/SnowRedistribution.hlsl:147](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L147)                                    | P+V+VR|                                                                                |
|   t1   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                  TerrainDepth                  |                                                [Common/HiZ/GrassHiZCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L5)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  TerrainDepth                  |                                                 [VR/DynamicNearClipCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/DynamicNearClipCS.hlsl#L4)                                                 | P+V+VR|                                                                                |
|   t1   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |               TerrainDepthTexture              |                                           [TerrainBlending/DepthBlend.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainBlending/DepthBlend.hlsl#L9)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 TexBlendSampler                |                                                                [Sky.hlsl:331](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L331)                                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TexBloodAlpha                 |                                                       [BloodSplatter.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L59)                                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    TexBloom                    |                               [PostProcessing/Composite/composite.ps.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L38)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexBloomIn                   |                                    [PostProcessing/CODBloom/bloom.ps.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/CODBloom/bloom.ps.hlsl#L17)                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float3>`             |                TexCloudModeling                |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L13)                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   TexComplexB                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L32)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               TexGrayscaleTexture              |                                                           [Particle.hlsl:378](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L378)                                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                    TexIFFT\_G                   |                                 [PostProcessing/PhysicalGlare/pack.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/pack.cs.hlsl#L4)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexIFFT\_RGB                  |                           [PostProcessing/PhysicalGlare/composite.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L22)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture3D<float4>`             |                     TexLUT                     |                                  [PostProcessing/ColorGrading/Apply.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Apply.hlsli#L14)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexLandColor2Sampler              |                                                           [Lighting.hlsl:770](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L770)                                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                 TexLogLuminance                |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L44)                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    TexMsLut                    |                                                 [PhysicalSky/Common.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L45)                                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                             [Effect.hlsl:441](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L441)                                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                           [Lighting.hlsl:810](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L810)                                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                            [Utility.hlsl:432](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L432)                                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_R                  |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L12)                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                TexPreviousFocus                |                                          [PostProcessing/DoF/dof.cs.hlsl:132](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L132)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                                           [RunGrass.hlsl:608](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L608)                                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexTransmittance                |                                         [PhysicalSky/Volumetrics.cs.hlsl:156](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L156)                                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexVelocity                  |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L16)                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TintMask1Tex                  |                                                        [ISAlphaBlend.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L29)                                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                  TraceTexture                  |                                   [ScreenSpaceShadows/LocalContactCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L18)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                      UITex                     |                                              [HDRDisplay/HDROutputCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/HDROutputCS.hlsl#L12)                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                      UITex                     |                                               [Screenshot/CompositeCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Screenshot/CompositeCS.hlsl#L2)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    UITexture                   |                                        [Menu/BackgroundBlurHorizontal.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlurHorizontal.hlsl#L5)                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture3D<float4>`             |                    Velocity                    |                      [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L49)                      | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                VelocityLifetime                |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:98](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L98)                                   | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                VelocityLifetime                |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L60)                                 | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                VelocityLifetime                |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:106](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L106)                                    | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                VelocityLifetime                |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L63)   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  WaterMaskTex                  |                                                  [ISApplyReflections.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L19)                                                  | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                WaveInputSources                |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L11)           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   historyTex                   |                                                        [ISTemporalAA.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L19)                                                        | P+V+VR|                                                                                |
|   t1   |       |         `StructuredBuffer<LightGrid>`        |                   lightGridIn                  |                                        [LightLimitFix/ShadowDemandCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L25)                                        | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<Light>`          |                     lights                     |                                      [LightLimitFix/ClusterCullingCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L15)                                      | P+V+VR|                      [Unmatched](#hlsl-light-commonhlsli)                      |
|   t1   |       |              `Texture2D<float4>`             |                    sceneTex                    |                                                         [ISDebugSnow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDebugSnow.hlsl#L15)                                                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                      srcAo                     |                                          [ScreenSpaceGI/reproject.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L19)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                      srcAo                     |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L18)                                         | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                      srcAo                     |                                            [ScreenSpaceGI/upsample.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L7)                                            | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                  srcCurrDepth                  |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L14)                                     | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<half4>`              |               srcNormalRoughness               |                                               [ScreenSpaceGI/blur.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L13)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                                                 [ScreenSpaceGI/gi.cs.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L39)                                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<uint4>`              |                 uintStencilTex                 |                                                       [ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L21)                                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 waterHistoryTex                |                                                        [ISWaterBlend.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L25)                                                        | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float>`              |                    Geometry                    |                                    [PhysicalSnow/SnowRedistribution.hlsl:149](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L149)                                    | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float>`              |               OverheadHeightField              |      [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L11)      | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                SSRReflectionTex                |                                                              [Water.hlsl:395](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L395)                                                              | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  SsgiAoTexture                 |                                                 [DeferredCompositeCS.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L50)                                                 | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float3>`             |                TexCirrusPatterns               |                                         [PhysicalSky/Volumetrics.cs.hlsl:167](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L167)                                         | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                   TexCoCTile                   |                                          [PostProcessing/DoF/dof.cs.hlsl:141](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L141)                                          | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |              TexLandNormal4Sampler             |                                                           [Lighting.hlsl:778](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L778)                                                           | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TexProjDetail                 |                                                           [Lighting.hlsl:850](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L850)                                                           | P+V+VR|                                                                                |
|   t10  |       |          `StructuredBuffer<float4>`          |                  TexWaveKernel                 |            [PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L6)            | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TintMask10Tex                 |                                                        [ISAlphaBlend.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L38)                                                        | P+V+VR|                                                                                |
|   t10  |       |               `Texture2D<uint>`              |                     srcMode                    |                                                 [ScreenSpaceGI/gi.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L48)                                                 | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float>`              |                   srcNDCDepth                  |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L24)                                     | P+V+VR|                                                                                |
|  t100  |       |              `Texture2D<float4>`             |                   Deformation                  |                                  [GrassCollision/GrassCollisionField.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/GrassCollisionField.hlsli#L8)                                  | P+V+VR|                                                                                |
|  t100  |       |              `Texture2D<float2>`             |                TexUpperSunDepth                |                                                [PhysicalSky/MidCloud.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloud.hlsli#L9)                                                | P+V+VR|                                                                                |
|  t101  |       |              `Texture2D<float4>`             |               PreviousDeformation              |                                  [GrassCollision/GrassCollisionField.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/GrassCollisionField.hlsli#L9)                                  | P+V+VR|                                                                                |
|  t101  |       |              `Texture2D<float>`              |                  TexMiddleWarp                 |                                               [PhysicalSky/MidCloud.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloud.hlsli#L10)                                               | P+V+VR|                                                                                |
|  t102  |       |   `StructuredBuffer<DemandShadowLightData>`  |                  DemandShadows                 |                                        [LightLimitFix/ShadowDemandCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L49)                                        | P+V+VR|                                                                                |
|  t102  |       |      `StructuredBuffer<ShadowLightData>`     |                     Shadows                    |                                       [LightLimitFix/LightLimitFix.hlsli:176](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L176)                                       | P+V+VR|              [Unmatched](#hlsl-shadowlightdata-lightlimitfixhlsli)             |
|  t103  |       |              `Texture2D<float>`              |                  TexMiddleCell                 |                                               [PhysicalSky/MidCloud.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloud.hlsli#L11)                                               | P+V+VR|                                                                                |
|  t104  |       |              `Texture2D<float>`              |                DemandShadowAtlas               |                                        [LightLimitFix/ShadowDemandCS.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L50)                                        | P+V+VR|                                                                                |
|  t104  |       |              `Texture2D<float>`              |                 ShadowAtlasTex                 |                                       [LightLimitFix/LightLimitFix.hlsli:178](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L178)                                       | P+V+VR|                                                                                |
|  t105  |       |              `Texture2D<float2>`             |                     Bounds                     |                                        [PhysicalSky/MidCloudBounds.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudBounds.cs.hlsl#L2)                                        | P+V+VR|                                                                                |
|  t105  |       |              `Texture2D<float2>`             |                 TexMiddleBounds                |                                          [PhysicalSky/MidCloudBounds.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudBounds.hlsli#L4)                                          | P+V+VR|                                                                                |
|  t106  |       |              `Texture2D<float4>`             |                 TexDiskPhaseLut                |                                               [PhysicalSky/DiskPhase.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/DiskPhase.hlsli#L6)                                               | P+V+VR|                                                                                |
|  t107  |       |              `Texture2D<float4>`             |                    TexDepth                    |                                                [FurShells/FurShells.hlsli:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/FurShells/FurShells.hlsli#L38)                                                | P+V+VR|                                                                                |
|  t109  |       |             `TextureCube<float4>`            |             TexLightningReflection             |                                                [PhysicalSky/Common.hlsli:596](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L596)                                                | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                    LandGrid                    |                                    [PhysicalSnow/SnowRedistribution.hlsl:150](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L150)                                    | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |               RawSSRReflectionTex              |                                                              [Water.hlsl:396](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L396)                                                              | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  SsgiYTexture                  |                                                 [DeferredCompositeCS.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L52)                                                 | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |        TexCharacterLightProjNoiseSampler       |                                                           [Lighting.hlsl:853](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L853)                                                           | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                TexCoCTileDilated               |                                          [PostProcessing/DoF/dof.cs.hlsl:142](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L142)                                          | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |              TexLandNormal5Sampler             |                                                           [Lighting.hlsl:779](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L779)                                                           | P+V+VR|                                                                                |
|   t11  |       |          `StructuredBuffer<float4>`          |                 TexWaveRegions                 |            [PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L7)            | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  TintMask11Tex                 |                                                        [ISAlphaBlend.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L39)                                                        | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float>`              |                 VegetationDepth                |     [ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli#L9)     | P+V+VR|                                                                                |
|  t110  |       |              `Texture2D<float>`              |                    TexVolTr                    |                                                [PhysicalSky/Common.hlsli:603](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L603)                                                | P+V+VR|                                                                                |
|  t111  |       |              `Texture2D<float4>`             |                    TexVolLum                   |                                                [PhysicalSky/Common.hlsli:604](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L604)                                                | P+V+VR|                                                                                |
|  t112  |       |              `Texture3D<float>`              |                 TexShadowVolume                |                                                [PhysicalSky/Common.hlsli:605](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L605)                                                | P+V+VR|                                                                                |
|  t112  |       |              `Texture3D<float>`              |                 TexShadowVolume                |                                               [PhysicalSky/LutGen.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LutGen.cs.hlsl#L14)                                               | P+V+VR|                                                                                |
|  t113  |       |              `Texture2D<float4>`             |              TexLightningChannels              |                                                [PhysicalSky/Common.hlsli:595](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L595)                                                | P+V+VR|                                                                                |
|  t114  |       |             `TextureCube<float>`             |                  TexVolCubeTr                  |                                                [PhysicalSky/Common.hlsli:606](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L606)                                                | P+V+VR|                                                                                |
|  t115  |       |             `TextureCube<float4>`            |                  TexVolCubeLum                 |                                                [PhysicalSky/Common.hlsli:607](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L607)                                                | P+V+VR|                                                                                |
|  t116  |       |              `Texture2D<float4>`             |               TexMediumCloudDepth              |                                                  [Common/ViewMedium.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewMedium.hlsli#L14)                                                  | P+V+VR|                                                                                |
|  t118  |       |          `StructuredBuffer<MapData>`         |                      Maps                      |                                              [LODShadows/LODShadows.hlsli:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L56)                                              | P+V+VR|                   [Unmatched](#hlsl-mapdata-lodshadowshlsli)                   |
|  t118  |       |         `StructuredBuffer<QuadData>`         |                      Quad                      |                                              [Common/LandscapeSeams.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L37)                                              | P+V+VR|                 [Unmatched](#hlsl-quaddata-landscapeseamshlsli)                |
|  t119  |       |              `Texture2D<float4>`             |                     Color0                     |                                              [Common/LandscapeSeams.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L39)                                              | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                OtherGainHistory                |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L19)                               | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                    STBlanket                   |                                          [PhysicalSnow/SnowTransport.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowTransport.hlsli#L7)                                          | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                 SsgiCoCgTexture                |                                                 [DeferredCompositeCS.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L53)                                                 | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                 TexGatherColor1                |                                          [PostProcessing/DoF/dof.cs.hlsl:143](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L143)                                          | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |              TexLandNormal6Sampler             |                                                           [Lighting.hlsl:780](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L780)                                                           | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |      TexRimSoftLightWorldMapOverlaySampler     |                                                           [Lighting.hlsl:854](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L854)                                                           | P+V+VR|                                                                                |
|   t12  |       |          `StructuredBuffer<float4>`          |                 TexWaveSources                 |            [PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L8)            | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                  TintMask12Tex                 |                                                        [ISAlphaBlend.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L40)                                                        | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float3>`             |                 VegetationMasks                |    [ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli#L10)    | P+V+VR|                                                                                |
|  t120  |       |              `Texture2D<float2>`             |                 ActorSnowGrain                 |            [ScreenSpacePhysicalParticles/Actors/ActorCoatingMaterial.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatingMaterial.hlsli#L9)            | P+V+VR|                                                                                |
|  t120  |       |              `Texture2D<float4>`             |                     Normal0                    |                                              [Common/LandscapeSeams.hlsli:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L40)                                              | P+V+VR|                                                                                |
|  t121  |       |              `Texture2D<float4>`             |                     Rmaos0                     |                                              [Common/LandscapeSeams.hlsli:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L41)                                              | P+V+VR|                                                                                |
|  t122  |       |              `Texture2D<float4>`             |                ActorBloodPigment               |           [ScreenSpacePhysicalParticles/Actors/ActorCoatingMaterial.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatingMaterial.hlsli#L11)           | P+V+VR|                                                                                |
|  t122  |       |              `Texture2D<float4>`             |                     Color1                     |                                              [Common/LandscapeSeams.hlsli:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L43)                                              | P+V+VR|                                                                                |
|  t123  |       |      `StructuredBuffer<CoatingTriangle>`     |                ActorGeneratedUV                |               [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L37)               | P+V+VR|            [Unmatched](#hlsl-coatingtriangle-actorgenerateduvhlsli)            |
|  t123  |       |              `Texture2D<float4>`             |                     Normal1                    |                                              [Common/LandscapeSeams.hlsli:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L44)                                              | P+V+VR|                                                                                |
|  t124  |       |              `Texture2D<float4>`             |                     Rmaos1                     |                                              [Common/LandscapeSeams.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L45)                                              | P+V+VR|                                                                                |
|  t124  |       |              `Texture2D<float4>`             |                    TexShell                    |                                                [FurShells/FurShells.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/FurShells/FurShells.hlsli#L37)                                                | P+V+VR|                                                                                |
|  t125  |       |              `Texture3D<float4>`             |                    Luminance                   |                                              [Common/ViewAtmosphere.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewAtmosphere.hlsli#L23)                                              | P+V+VR|                                                                                |
|  t126  |       |              `Texture2D<float4>`             |                 TexModelNormal                 |                                                [FurShells/FurShells.hlsli:92](https://github.com/doodlum/skyrim-community-shaders/blob/dev/FurShells/FurShells.hlsli#L92)                                                | P+V+VR|                                                                                |
|  t126  |       |              `Texture3D<float4>`             |                  Transmittance                 |                                              [Common/ViewAtmosphere.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewAtmosphere.hlsli#L24)                                              | P+V+VR|                                                                                |
|  t127  |       |        `StructuredBuffer<Parameters>`        |                      Data                      |                                              [Common/ViewAtmosphere.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewAtmosphere.hlsli#L25)                                              | P+V+VR|                [Unmatched](#hlsl-parameters-viewatmospherehlsli)               |
|  t127  |       |               `Buffer<float4>`               |                   VertexData                   |                                                  [TreeWind/TreeWind.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWind/TreeWind.hlsli#L19)                                                  | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float>`              |                OtherDepthHistory               |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L20)                               | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float2>`             |                     STFine                     |                                          [PhysicalSnow/SnowTransport.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowTransport.hlsli#L8)                                          | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |               SsgiSpecularTexture              |                                                 [DeferredCompositeCS.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L54)                                                 | P+V+VR|                                                                                |
|   t13  |       |               `Texture2D<sh2>`               |                TexCloudAmbientSH               |                                         [PhysicalSky/Volumetrics.cs.hlsl:170](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L170)                                         | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |                 TexGatherColor2                |                                          [PostProcessing/DoF/dof.cs.hlsl:144](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L144)                                          | P+V+VR|                                                                                |
|   t13  |       |           `StructuredBuffer<uint>`           |                  TexWaveTiles                  |            [PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L9)            | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |          TexWorldMapOverlaySnowSampler         |                                                           [Lighting.hlsl:857](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L857)                                                           | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |                  TintMask13Tex                 |                                                        [ISAlphaBlend.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L41)                                                        | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float2>`             |             VegetationMotionVectors            |    [ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli#L11)    | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                 TexGatherColor3                |                                          [PostProcessing/DoF/dof.cs.hlsl:145](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L145)                                          | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                                           [Lighting.hlsl:866](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L866)                                                           | P+V+VR|                                                                                |
|   t14  |       |              `Texture3D<float>`              |                 TexShadowVolume                |                                          [PhysicalSky/Volumetrics.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L21)                                          | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                  TintMask14Tex                 |                                                        [ISAlphaBlend.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L42)                                                        | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                VegetationNormals               |    [ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli#L12)    | P+V+VR|                                                                                |
|   t15  |       |      `StructuredBuffer<SSPPRenderClass>`     |           SSPPVisibilityRenderClasses          |                [ScreenSpacePhysicalParticles/Core/ParticleVisibility.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleVisibility.hlsli#L9)                | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |                TexCloudBoundary                |                                         [PhysicalSky/Volumetrics.cs.hlsl:173](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L173)                                         | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float>`              |                  TexGatherCoC1                 |                                          [PostProcessing/DoF/dof.cs.hlsl:146](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L146)                                          | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |             TexLandLodNoiseSampler             |                                                           [Lighting.hlsl:863](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L863)                                                           | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |                  TintMask15Tex                 |                                                        [ISAlphaBlend.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L43)                                                        | P+V+VR|                                                                                |
|   t16  |       |              `Texture2D<float2>`             |              TexCloudHeightBounds              |                                         [PhysicalSky/Volumetrics.cs.hlsl:174](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L174)                                         | P+V+VR|                                                                                |
|   t16  |       |              `Texture2D<float>`              |                  TexGatherCoC2                 |                                          [PostProcessing/DoF/dof.cs.hlsl:147](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L147)                                          | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float4>`             |                  DepthTexture                  |                                                 [Common/SharedData.hlsli:997](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L997)                                                 | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                 TexDepthSampler                |                                                                [Sky.hlsl:391](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L391)                                                                | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                  TexGatherCoC3                 |                                          [PostProcessing/DoF/dof.cs.hlsl:148](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L148)                                          | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                 TexVolHistoryTr                |                                         [PhysicalSky/Volumetrics.cs.hlsl:205](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L205)                                         | P+V+VR|                                                                                |
|   t18  |       |           `StructuredBuffer<uint>`           |               ActorLookupBindings              |             [ScreenSpacePhysicalParticles/Actors/ActorLookupBindings.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookupBindings.hlsli#L3)             | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float2>`             |                 SharedShadowMap                |                                 [VolumetricShadows/VolumetricShadows.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VolumetricShadows/VolumetricShadows.hlsli#L9)                                 | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float>`              |                TexReduceCoCInput               |                                          [PostProcessing/DoF/dof.cs.hlsl:149](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L149)                                          | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float4>`             |                TexVolHistoryLum                |                                         [PhysicalSky/Volumetrics.cs.hlsl:206](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L206)                                         | P+V+VR|                                                                                |
|   t19  |       |           `StructuredBuffer<uint>`           |                ActorMeshBindings               |             [ScreenSpacePhysicalParticles/Actors/ActorLookupBindings.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookupBindings.hlsli#L4)             | P+V+VR|                                                                                |
|   t19  |       |          `StructuredBuffer<float4>`          |                  BokehSamples                  |                                          [PostProcessing/DoF/dof.cs.hlsl:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L153)                                          | P+V+VR|                                                                                |
|   t19  |       |              `Texture3D<float4>`             |  ExponentialHeightFogIntegratedLightScattering |                          [ExponentialHeightFog/ExponentialHeightFog.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/ExponentialHeightFog.hlsli#L23)                          | P+V+VR|                                                                                |
|   t19  |       |              `Texture2D<float4>`             |                TexVolHistoryAux                |                                         [PhysicalSky/Volumetrics.cs.hlsl:207](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L207)                                         | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:99](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L99)                                   | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L61)                                 | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:107](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L107)                                    | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L5)                 | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |                      [ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl#L6)                      | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L64)   | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                      Area0                     |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L3)                     | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     AvgTex                     |                                                               [ISHDR.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L31)                                                               | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  BackModeling                  |                                              [PhysicalSky/StormNdf.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L7)                                              | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     Blanket                    |                                             [SnowDeformation/Common.hlsli:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L59)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                BloodNormalAtlas                |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L66)                                   | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                  BoundaryDepth                 |                                        [InteriorSun/PhysicalOpenings.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L19)                                        | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<Brush>`          |                     Brushes                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:217](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L217)                    | P+V+VR|                    [Unmatched](#hlsl-brush-actorlookuphlsl)                    |
|   t2   |       |              `Texture3D<float4>`             |                CascadeVelocity2                |                [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L7)                | P+V+VR|                                                                                |
|   t2   |       |     `StructuredBuffer<SSPPCollisionRule>`    |                 CollisionRules                 |       [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L7)       | P+V+VR|            [Unmatched](#hlsl-ssppcollisionrule-particlecommonhlsli)            |
|   t2   |       |          `StructuredBuffer<float4>`          |                   CoreWeights                  |              [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L5)              | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint>`           |                    Counters                    |    [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L11)    | P+V+VR|                                                                                |
|   t2   |       |             `TextureCube<float4>`            |                 DefaultCubemap                 |                                       [DynamicCubemaps/InferCubemapCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/InferCubemapCS.hlsl#L7)                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                    DepthTex                    |                                                      [ISDepthOfField.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L40)                                                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                             [ISReflectionsRayTracing.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L32)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                          [PostProcessing/DoF/dof.cs.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L133)                                          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                                  [VR/VRPostProcessCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L16)                                                  | P+V+VR|                                                                                |
|   t2   |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                                          [Skylighting/UpdateProbesCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L22)                                          | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-updateprobescshlsl)        |
|   t2   |       |              `Texture2D<float4>`             |                 DisplacementTex                |                                                              [Water.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L387)                                                              | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint>`           |                     FreeIDs                    |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L10)                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                   GuideDepth                   |                                [Upscaling/NeuralRendering/GainReuseCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L7)                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                       HiZ                      |                                  [GrassOptimizations/GrassCullingCS.hlsl:123](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L123)                                  | P+V+VR|                                                                                |
|   t2   |       |                   `Buffer`                   |                 InstanceRecords                |                                                           [RunGrass.hlsl:195](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L195)                                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture1D<float>`              |              InverseRepartitionTex             |                                    [ISVolumetricLightingAccumulateCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L14)                                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    LeafAtlas                   |                                [PhysicalLeaves/PhysicalLeavesShared.hlsl:145](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L145)                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |             LightScatteringHistory             |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L5)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    LowOutput                   |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L16)                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  MainBufferTex                 |                                                  [ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L20)                                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                    MaskInput                   |                                             [PhysicalSky/LocalNdf.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L16)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                     MaskTex                    |                                         [UnderwaterFogToDepthOfField.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L30)                                         | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MaskTexture                  |                             [SubsurfaceScattering/DiffuseExtractionCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L6)                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MaskTexture                  |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L5)                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    MasksTex                    |                                                       [ISIBLensFlare.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L18)                                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MediumMsLut                  |                                   [ViewAtmosphere/LightScattering.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L12)                                   | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint4>`          |                    Metadata                    |            [ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl#L5)            | P+V+VR|                                                                                |
|   t2   |       |               `Texture2D<uint>`              |                  MixedSources                  |                                           [PhysicalBlood/WaterBloodCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L7)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                MotionVectorMask                |                                          [Upscaling/EncodeTexturesCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L12)                                          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                                                        [ISDownsample.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L19)                                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     MvecTex                    |                  [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L19)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  NeuralOutput                  |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L13)                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                     Noise2                     |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L26)                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                     Noise2                     |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L21)                                     | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     Noise2                     |                                          [PhysicalSky/NdfGenerate.cs.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L42)                                          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                   OldTerrain                   |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L50)               | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                 OverheadHeight                 |                  [ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl#L3)                  | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint4>`          |                ParticleMetadata                |        [ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl#L5)        | P+V+VR|                                                                                |
|   t2   |       |         `StructuredBuffer<GhostPath>`        |                      Paths                     |                            [PostProcessing/PhysicalLensFlare/optics.hlsli:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L36)                            | P+V+VR|                    [Unmatched](#hlsl-ghostpath-opticshlsli)                    |
|   t2   |       |          `StructuredBuffer<float4>`          |                   PositionAge                  |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L23)                   | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                    Positions                   |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L6)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               PreviousDeformation              |                                    [GrassCollision/CollisionUpdateCS.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L40)                                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 ReflectionMsLut                |                                        [ViewAtmosphere/Reflection.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Reflection.cs.hlsl#L15)                                        | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint>`           |               SSPPNewbornFreeIDs               |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L13)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                   SceneDepth                   |  [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L153)  | P+V+VR|                                                                                |
|   t2   |       |   `StructuredBuffer<SSPPSimulationProfile>`  |               SimulationProfiles               |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L22)      | P+V+VR|          [Unmatched](#hlsl-ssppsimulationprofile-particlecommonhlsli)          |
|   t2   |       |   `StructuredBuffer<SSPPSimulationProfile>`  |               SimulationProfiles               |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L5)             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                   SolidField                   |                                    [PhysicalSnow/SnowRedistribution.hlsl:148](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L148)                                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   SpecularTex                  |                                                 [ISLightingComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L22)                                                 | P+V+VR|                                                                                |
|   t2   |       |               `Texture2D<uint>`              |                   StencilTex                   |                                  [Upscaling/DepthRefractionUpscalePS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L22)                                  | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |              SurfaceNormalization              |                  [PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl:266](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl#L266)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |              TexAerialPerspective              |                                         [PhysicalSky/Volumetrics.cs.hlsl:157](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L157)                                         | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |               TexCloudProfileLUT               |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L14)                                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |             TexDepthUtilitySampler             |                                                            [Utility.hlsl:433](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L433)                                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |                 TexDisplayLut0                 |                             [PostProcessing/ColorGrading/colorgrading.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L8)                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    TexFlare                    |                               [PostProcessing/Composite/composite.ps.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L42)                               | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TexFlareColor                 |                                                       [BloodSplatter.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L60)                                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                    TexIFFT\_B                   |                                 [PostProcessing/PhysicalGlare/pack.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/pack.cs.hlsl#L5)                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |              TexLandColor3Sampler              |                                                           [Lighting.hlsl:771](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L771)                                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float2>`             |                TexLuminanceGrid                |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L45)                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 TexNeighborMax                 |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L17)                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexNoiseGradSampler              |                                                                [Sky.hlsl:332](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L332)                                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 TexNoiseSampler                |                                                             [Effect.hlsl:442](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L442)                                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                           [RunGrass.hlsl:610](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L610)                                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |        TexPrecipitationOcclusionTexture        |                                                           [Particle.hlsl:381](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L381)                                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |        TexPrecipitationOcclusionTexture        |                                                    [RealRain/Layers.hlsl:169](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L169)                                                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_G                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L13)                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexSpecularSampler               |                                                           [Lighting.hlsl:813](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L813)                                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TintMask2Tex                  |                                                        [ISAlphaBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L30)                                                        | P+V+VR|                                                                                |
|   t2   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |           TransitionRouteDescriptors           |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L4)               | P+V+VR|                                                                                |
|   t2   |       |               `Texture2D<uint>`              |                UnrepairableMask                |                                     [VRStereoOptimizations/StencilCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/StencilCS.hlsl#L21)                                     | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |                      VLTex                     |                                           [ISApplyVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L27)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                      Water                     |                                         [PhysicalSnow/ElevatedSurvey.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L56)                                         | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                 WaveSourceInput                |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L14)           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    depthTex                    |                                                      [ISSAOComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L25)                                                      | P+V+VR|                                                                                |
|   t2   |       |           `StructuredBuffer<uint>`           |                lightIndexListIn                |                                        [LightLimitFix/ShadowDemandCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L26)                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 motionBufferTex                |                                                        [ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L26)                                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                  srcCurrNormal                 |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L15)                                     | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     srcIlY                     |                                          [ScreenSpaceGI/reproject.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L21)                                          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     srcIlY                     |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L20)                                         | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                     srcIlY                     |                                            [ScreenSpaceGI/upsample.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L8)                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                                                 [ScreenSpaceGI/gi.cs.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L40)                                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   velocityTex                  |                                                        [ISTemporalAA.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L20)                                                        | P+V+VR|                                                                                |
|   t20  |       |              `Texture2D<float4>`             |                Glint2023NoiseMap               |                                            [Common/Glints/Glints2023.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Glints/Glints2023.hlsli#L7)                                            | P+V+VR|                                                                                |
|   t20  |       |              `Texture2D<float>`              |                   TexVolLowTr                  |                                         [PhysicalSky/Volumetrics.cs.hlsl:208](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L208)                                         | P+V+VR|                                                                                |
|   t21  |       |              `Texture2D<float4>`             |                  TexVolLowLum                  |                                         [PhysicalSky/Volumetrics.cs.hlsl:209](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L209)                                         | P+V+VR|                                                                                |
|   t22  |       |              `Texture3D<float4>`             |ExponentialHeightFogIntegratedLightScatteringFar|                          [ExponentialHeightFog/ExponentialHeightFog.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/ExponentialHeightFog.hlsli#L24)                          | P+V+VR|                                                                                |
|   t22  |       |              `Texture2D<float4>`             |                  TexVolLowAux                  |                                         [PhysicalSky/Volumetrics.cs.hlsl:210](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L210)                                         | P+V+VR|                                                                                |
|   t23  |       |             `TextureCube<float>`             |                TexCubeHistoryTr                |                                         [PhysicalSky/Volumetrics.cs.hlsl:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L215)                                         | P+V+VR|                                                                                |
|   t23  |       |              `Texture2D<float4>`             |                    TexDetail                   |                                               [DetailMaps/DetailMaps.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DetailMaps/DetailMaps.hlsli#L8)                                               | P+V+VR|                                                                                |
|   t24  |       |             `TextureCube<float4>`            |                TexCubeHistoryLum               |                                         [PhysicalSky/Volumetrics.cs.hlsl:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L216)                                         | P+V+VR|                                                                                |
|   t25  |       |              `Texture3D<float4>`             |               SSPPForceVelocity0               |               [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L9)               | P+V+VR|                                                                                |
|   t25  |       |             `TextureCube<float4>`            |                TexCubeHistoryAux               |                                         [PhysicalSky/Volumetrics.cs.hlsl:217](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L217)                                         | P+V+VR|                                                                                |
|   t26  |       |             `TextureCube<float>`             |             CloudSelfShadowTexture             |                                          [CloudShadows/CloudShadows.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/CloudShadows/CloudShadows.hlsli#L13)                                          | P+V+VR|                                                                                |
|   t26  |       |              `Texture3D<float4>`             |               SSPPForceVelocity1               |              [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L10)              | P+V+VR|                                                                                |
|   t26  |       |             `TextureCube<float>`             |                 TexCubeTraceTr                 |                                         [PhysicalSky/Volumetrics.cs.hlsl:218](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L218)                                         | P+V+VR|                                                                                |
|   t27  |       |              `Texture2D<float4>`             |              GrassWindSpringDebug              |                                                 [DeferredCompositeCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L20)                                                 | P+V+VR|                                                                                |
|   t27  |       |              `Texture2D<uint4>`              |                 LodTerrainData                 |                      [ExtendedMaterials/ExtendedMaterialsLodTerrain.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsLodTerrain.hlsli#L15)                      | P+V+VR|                                                                                |
|   t27  |       |              `Texture3D<float4>`             |               SSPPForceVelocity2               |              [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L11)              | P+V+VR|                                                                                |
|   t27  |       |             `TextureCube<float4>`            |                 TexCubeTraceLum                |                                         [PhysicalSky/Volumetrics.cs.hlsl:219](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L219)                                         | P+V+VR|                                                                                |
|   t28  |       |              `Texture3D<float4>`             |               SSPPForceVelocity3               |              [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L12)              | P+V+VR|                                                                                |
|   t28  |       |             `TextureCube<float4>`            |                 TexCubeTraceAux                |                                         [PhysicalSky/Volumetrics.cs.hlsl:220](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L220)                                         | P+V+VR|                                                                                |
|   t29  |       |              `Texture2D<float>`              |                TexCloudResultTr                |                                               [PhysicalSky/CloudBlur.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L6)                                               | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<float>`          |                   Adaptation                   |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L14)                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |                             [SubsurfaceScattering/DiffuseExtractionCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L4)                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L6)                                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    AlphaTex                    |                                             [ISReflectionsRayTracing.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L33)                                             | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L23)      | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                      Area1                     |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L4)                     | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   AvgDepthTex                  |                                                      [ISDepthOfField.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L41)                                                      | P+V+VR|                                                                                |
|   t3   |       |              `Texture3D<float4>`             |                CascadeVelocity3                |                [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L8)                | P+V+VR|                                                                                |
|   t3   |       |               `Texture2D<uint>`              |                 CoherentSources                |                                           [PhysicalBlood/WaterBloodCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L8)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |            ConservativeDepthTexture            |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L6)                  | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                     Contact                    |            [ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl#L6)            | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                    Contacts                    |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L7)                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                   CoreHeight                   |                                              [PhysicalSky/StormNdf.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L8)                                              | P+V+VR|                                                                                |
|   t3   |       |             `TextureCube<float4>`            |                   CubeMapTex                   |                                                              [Water.hlsl:388](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L388)                                                              | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                   DepthInput                   |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L17)                                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    DepthMask                   |                                          [Upscaling/EncodeTexturesCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L13)                                          | P+V+VR|                                                                                |
|   t3   |       |    `StructuredBuffer<SSPPParticleFeature>`   |                    Features                    |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L6)             | P+V+VR|           [Unmatched](#hlsl-ssppparticlefeature-particlecommonhlsli)           |
|   t3   |       |              `Texture2D<float2>`             |                     Field1                     |                                             [SnowDeformation/Common.hlsli:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L60)                                             | P+V+VR|                                                                                |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                               [PostProcessing/PhysicalLensFlare/beam.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L10)                               | P+V+VR|                       [Unmatched](#hlsl-job-opticshlsli)                       |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L21)                           | P+V+VR|                                                                                |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L4)                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   LeafNormal                   |                                [PhysicalLeaves/PhysicalLeavesShared.hlsl:146](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L146)                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float3>`             |                  MasksTexture                  |                                                 [DeferredCompositeCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L18)                                                 | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<Region>`          |                 MeasuredRegions                |                                       [InteriorSun/PhysicalOpenings.hlsl:213](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L213)                                       | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint4>`          |                    Metadata                    |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L62)                                 | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint4>`          |                    Metadata                    |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L6)                 | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                   MotionGuide                  |                                [Upscaling/NeuralRendering/GainReuseCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L8)                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                     Noise3                     |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L27)                                       | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                     Noise3                     |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L22)                                     | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     Noise3                     |                                          [PhysicalSky/NdfGenerate.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L43)                                          | P+V+VR|                                                                                |
|   t3   |       |              `Texture3D<float>`              |                    NoiseTex                    |                                    [ISVolumetricLightingAccumulateCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L15)                                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                NormalsSSRMaskTex               |                                                      [ISSAOComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L26)                                                      | P+V+VR|                                                                                |
|   t3   |       |    `StructuredBuffer<ActorSurfaceRecord>`    |                  PaintSurfaces                 |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:220](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L220)                    | P+V+VR|                                                                                |
|   t3   |       |   `StructuredBuffer<SSPPParticleTemplate>`   |                ParticleTemplates               |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L11)                | P+V+VR|           [Unmatched](#hlsl-ssppparticletemplate-particlecommonhlsli)          |
|   t3   |       |              `Texture2D<float2>`             |                PreviousVelocity                |                                    [GrassCollision/CollisionUpdateCS.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L41)                                    | P+V+VR|                                                                                |
|   t3   |       |         `StructuredBuffer<SnowNode>`         |                 Redistribution                 |                             [SnowDeformation/SnowDeformationBlanketCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationBlanketCS.hlsl#L5)                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture1D<float4>`             |                 RepartitionTex                 |                                           [ISApplyVolumetricLighting.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L28)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                                 [ISLightingComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L23)                                                 | P+V+VR|                                                                                |
|   t3   |       |   `StructuredBuffer<SSPPParticleTemplate>`   |              SSPPNewbornTemplates              |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L14)                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                 SceneDepthCopy                 |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L62)                                   | P+V+VR|                                                                                |
|   t3   |       |       `StructuredBuffer<SnowTerminal>`       |                   SettledSnow                  |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L24)                   | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint2>`          |                   SliceTable                   |                                  [GrassOptimizations/GrassCullingCS.hlsl:125](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L125)                                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                     SnowMap                    |                                         [PhysicalSnow/ElevatedSurvey.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L57)                                         | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                  SourceRegions                 |              [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L6)              | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                SourceWaveKernel                |            [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L3)            | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint>`           |                  TailWorkTiles                 |               [PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L6)               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |               TexBlurredLuminance              |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L46)                       | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float3>`             |              TexCloudAdjustmentLUT             |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L15)                                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                   TexCoCInput                  |                                          [PostProcessing/DoF/dof.cs.hlsl:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L134)                                          | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    TexDepth                    |                                         [PhysicalSky/Volumetrics.cs.hlsl:159](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L159)                                         | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    TexDepth                    |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L18)                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexDepthSamplerEffect             |                                                             [Effect.hlsl:443](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L443)                                                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture3D<float4>`             |                 TexDisplayLut1                 |                             [PostProcessing/ColorGrading/colorgrading.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L9)                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   TexFlareHDR                  |                                                       [BloodSplatter.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L61)                                                       | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    TexGlare                    |                               [PostProcessing/Composite/composite.ps.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L46)                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexLandColor4Sampler              |                                                           [Lighting.hlsl:772](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L772)                                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_G                  |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L14)                            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexProjDiffuseSampler             |                                                           [Lighting.hlsl:821](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L821)                                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                                           [RunGrass.hlsl:611](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L611)                                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexTintSampler                 |                                                           [Lighting.hlsl:816](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L816)                                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                TexUnderwaterMask               |                                                           [Particle.hlsl:382](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L382)                                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                TexUnderwaterMask               |                                                   [RealRain/Curtains.hlsl:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L73)                                                   | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                TexUnderwaterMask               |                                                    [RealRain/Layers.hlsl:170](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L170)                                                    | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<int4>`           |                    TileList                    |                                [SnowDeformation/SnowDeformationCopyCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationCopyCS.hlsl#L5)                                | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<int4>`           |                    TileList                    |                             [SnowDeformation/SnowDeformationUpdateCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationUpdateCS.hlsl#L12)                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  TintMask3Tex                  |                                                        [ISAlphaBlend.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L31)                                                        | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |              TransitionPositionAge             |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L5)               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                      Water                     |                                    [PhysicalSnow/SnowRedistribution.hlsl:151](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L151)                                    | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                  WaveBoundary                  |            [PostProcessing/PhysicalLensImaging/diffraction\_boundary.hlsli:86](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_boundary.hlsli#L86)            | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                 WaveTileRegions                |            [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L9)            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                   WideCenters                  |                                        [InteriorSun/PhysicalOpenings.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L20)                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 depthBufferTex                 |                                                        [ISWaterBlend.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L27)                                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    depthTex                    |                                                        [ISTemporalAA.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L21)                                                        | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<Light>`          |                     lights                     |                                        [LightLimitFix/ShadowDemandCS.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L27)                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                    srcIlCoCg                   |                                          [ScreenSpaceGI/reproject.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L22)                                          | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                    srcIlCoCg                   |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L21)                                         | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half2>`              |                    srcIlCoCg                   |                                            [ScreenSpaceGI/upsample.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L9)                                            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     srcIlY                     |                                               [ScreenSpaceGI/blur.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L15)                                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half3>`              |                   srcPrevGeo                   |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L16)                                     | P+V+VR|                                                                                |
|   t30  |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                                    [DynamicCubemaps/DynamicCubemaps.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/DynamicCubemaps.hlsli#L16)                                    | P+V+VR|                                                                                |
|   t30  |       |              `Texture2D<float4>`             |                TexCloudResultLum               |                                               [PhysicalSky/CloudBlur.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L7)                                               | P+V+VR|                                                                                |
|   t31  |       |             `TextureCube<float3>`            |                   EnvTexture                   |                                    [DynamicCubemaps/DynamicCubemaps.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/DynamicCubemaps.hlsli#L17)                                    | P+V+VR|                                                                                |
|   t31  |       |             `TextureCube<float3>`            |                MediumEnvironment               |                                   [ViewAtmosphere/LightScattering.cs.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L62)                                   | P+V+VR|                                                                                |
|   t31  |       |              `Texture2D<float4>`             |                TexCloudResultAux               |                                               [PhysicalSky/CloudBlur.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L8)                                               | P+V+VR|                                                                                |
|   t35  |       |          `StructuredBuffer<float4>`          |                 LocalNdfWeights                |                                         [PhysicalSky/Volumetrics.cs.hlsl:224](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L224)                                         | P+V+VR|                                                                                |
|   t35  |       |           `StructuredBuffer<Light>`          |                     lights                     |                                        [LightLimitFix/LightLimitFix.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L30)                                        | P+V+VR|                                                                                |
|   t36  |       |           `StructuredBuffer<uint>`           |                    lightList                   |                                        [LightLimitFix/LightLimitFix.hlsli:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L68)                                        | P+V+VR|                                                                                |
|   t36  |       |               `Texture2D<uint>`              |               nativeClusterWords               |                                        [LightLimitFix/LightLimitFix.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L45)                                        | P+V+VR|                                                                                |
|   t37  |       |         `StructuredBuffer<LightGrid>`        |                    lightGrid                   |                                        [LightLimitFix/LightLimitFix.hlsli:69](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L69)                                        | P+V+VR|                                                                                |
|   t37  |       |           `StructuredBuffer<uint4>`          |              nativeClusterMetadata             |                                        [LightLimitFix/LightLimitFix.hlsli:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L46)                                        | P+V+VR|                                                                                |
|   t38  |       |              `Texture2D<float4>`             |                   SnowAlbedo                   |                                                [SnowCover/SnowCover.hlsli:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L43)                                                | P+V+VR|                                                                                |
|   t38  |       |              `Texture3D<float>`              |             TexShadowVolumeHistory             |                                        [PhysicalSky/Volumetrics.cs.hlsl:1741](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L1741)                                        | P+V+VR|                                                                                |
|   t39  |       |              `Texture2D<float3>`             |                   SnowNormal                   |                                                [SnowCover/SnowCover.hlsli:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L44)                                                | P+V+VR|                                                                                |
|   t39  |       |             `TextureCube<float4>`            |            TexCloudGroundReflection            |                                         [PhysicalSky/Volumetrics.cs.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L171)                                         | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                    Activity1                   |                                             [SnowDeformation/Common.hlsli:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L61)                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                      Area2                     |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L5)                     | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     Blanket                    |                                    [PhysicalSnow/SnowRedistribution.hlsl:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L152)                                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  BlanketRaise                  |                                        [SnowDeformation/BlanketRaise.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/BlanketRaise.hlsli#L8)                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               BloodRibbonTexture               |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L58)                                   | P+V+VR|                                                                                |
|   t4   |       |        `StructuredBuffer<CullBucket>`        |                     Buckets                    |                                  [GrassOptimizations/GrassCullingCS.hlsl:105](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L105)                                  | P+V+VR|                [Unmatched](#hlsl-cullbucket-grasscullingcshlsl)                |
|   t4   |       |          `StructuredBuffer<Bundle>`          |                     Bundles                    |                               [PostProcessing/PhysicalLensFlare/beam.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L11)                               | P+V+VR|                      [Unmatched](#hlsl-bundle-opticshlsli)                     |
|   t4   |       |          `StructuredBuffer<Bundle>`          |                     Bundles                    |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L5)                               | P+V+VR|                                                                                |
|   t4   |       |               `Texture3D<uint>`              |                CascadeOccupancy0               |                [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L9)                | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float4>`          |                   ContactData                  |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L63)                                 | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float4>`          |                   ContactData                  |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:108](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L108)                                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  CoreModeling                  |                                              [PhysicalSky/StormNdf.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormNdf.cs.hlsl#L9)                                              | P+V+VR|                                                                                |
|   t4   |       |        `Texture2D<SCENE_DEPTH_FORMAT>`       |                  DepthTexture                  |                                                 [DeferredCompositeCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L31)                                                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                  FarthestDepth                 |                                   [ViewAtmosphere/LightScattering.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L13)                                   | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     FogTex                     |                                                 [ISLightingComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L24)                                                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                   GainHistory                  |                                [Upscaling/NeuralRendering/GainReuseCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L9)                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                    LandGrid                    |                             [SnowDeformation/SnowDeformationBlanketCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationBlanketCS.hlsl#L6)                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  LeafRoughness                 |                                [PhysicalLeaves/PhysicalLeavesShared.hlsl:147](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L147)                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  LocalModeling                 |                                          [PhysicalSky/NdfGenerate.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L44)                                          | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  LocalWeather                  |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L28)                                       | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  LocalWeather                  |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L23)                                     | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     MaskTex                    |                                                      [ISDepthOfField.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L42)                                                      | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                   MotionInput                  |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L18)                                  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               NoiseGradSamplerTex              |                                           [ISApplyVolumetricLighting.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L29)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  NormalTexture                 |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L7)                                  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  Normals01Tex                  |                                                              [Water.hlsl:389](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L389)                                                              | P+V+VR|                                                                                |
|   t4   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |             ParticleAuxiliaryState             |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L7)                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     Pigment                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:219](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L219)                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |          PrevConservativeDepthTexture          |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L7)                  | P+V+VR|                                                                                |
|   t4   |       |               `Texture2D<uint>`              |                  PreviousTiles                 |                                           [PhysicalBlood/WaterBloodCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L9)                                           | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float2>`          |                PupilCoordinates                |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L37)                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |               RestingWaterHeight               |                  [ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli#L14)                  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                     SceneZ                     |                                         [PhysicalSnow/ElevatedSurvey.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L58)                                         | P+V+VR|                                                                                |
|   t4   |       |                   `Buffer`                   |                   SettledArgs                  |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L25)                   | P+V+VR|                                                                                |
|   t4   |       |             `TextureCube<float4>`            |                SkyReflectionTex                |                                             [ISReflectionsRayTracing.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L34)                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                SolidHeightField                |       [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L9)       | P+V+VR|                                                                                |
|   t4   |       |     `StructuredBuffer<DiffractionSource>`    |                     Sources                    |             [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L11)             | P+V+VR|          [Unmatched](#hlsl-diffractionsource-diffraction_imagecshlsl)          |
|   t4   |       |              `Texture2D<float>`              |                SpawnSolidHeight                |            [ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli#L7)            | P+V+VR|                                                                                |
|   t4   |       |                   `Buffer`                   |                  TailDispatch                  |               [PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L7)               | P+V+VR|                                                                                |
|   t4   |       |           `StructuredBuffer<float>`          |                  TexAdaptation                 |                               [PostProcessing/Composite/composite.ps.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L50)                               | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                TexDetailSampler                |                                                           [Lighting.hlsl:817](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L817)                                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture3D<float4>`             |                 TexDisplayLut2                 |                            [PostProcessing/ColorGrading/colorgrading.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L10)                            | P+V+VR|                                                                                |
|   t4   |       |             `TextureCube<float4>`            |                  TexEnvSampler                 |                                                           [Lighting.hlsl:825](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L825)                                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                                             [Effect.hlsl:444](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L444)                                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexLandColor5Sampler              |                                                           [Lighting.hlsl:773](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L773)                                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexParallaxSampler               |                                                           [Lighting.hlsl:830](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L830)                                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                  TexSceneDepth                 |                                                   [RealRain/Curtains.hlsl:74](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L74)                                                   | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                  TexSceneDepth                 |                                                    [RealRain/Layers.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L171)                                                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_B                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L15)                            | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexSubsurfaceSampler              |                                                           [RunGrass.hlsl:613](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L613)                                                           | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float2>`          |                 TileDepthRange                 |                                        [LightLimitFix/ShadowDemandCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L31)                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  TintMask4Tex                  |                                                        [ISAlphaBlend.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L32)                                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                    ToneData                    |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L15)                           | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float4>`          |              TransitionAppearance              |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L6)               | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     maskTex                    |                                                        [ISTemporalAA.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L22)                                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<half4>`              |                  srcGiSpecular                 |                                           [ScreenSpaceGI/upsample.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L10)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                    srcIlCoCg                   |                                               [ScreenSpaceGI/blur.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L16)                                               | P+V+VR|                                                                                |
|   t4   |       |               `Texture2D<uint>`              |                     srcMode                    |                                          [ScreenSpaceGI/reproject.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L24)                                          | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  srcMotionVec                  |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L17)                                     | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                 srcZenithDepth                 |                                           [Skylighting/UpdateProbesCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L6)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  waterMaskTex                  |                                                        [ISWaterBlend.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L28)                                                        | P+V+VR|                                                                                |
|   t40  |       |              `Texture2D<float4>`             |                    SnowRmaos                   |                                                [SnowCover/SnowCover.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L45)                                                | P+V+VR|                                                                                |
|   t40  |       |              `Texture2D<float4>`             |             TexCloudAmbientLighting            |                                            [PhysicalSky/CloudAmbient.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L6)                                            | P+V+VR|                                                                                |
|   t40  |       |              `Texture2D<float>`              |                 TexMediumDepth                 |                                         [ViewAtmosphere/Composite.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Composite.cs.hlsl#L17)                                         | P+V+VR|                                                                                |
|   t41  |       |              `Texture2D<float4>`             |                    IceAlbedo                   |                                                [SnowCover/SnowCover.hlsli:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L46)                                                | P+V+VR|                                                                                |
|   t41  |       |              `Texture3D<float2>`             |             TexCloudAmbientDensity             |                                            [PhysicalSky/CloudAmbient.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L7)                                            | P+V+VR|                                                                                |
|   t42  |       |              `Texture2D<float3>`             |                    IceNormal                   |                                                [SnowCover/SnowCover.hlsli:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L47)                                                | P+V+VR|                                                                                |
|   t42  |       |              `Texture3D<float4>`             |             TexCloudAmbientSource0             |                                            [PhysicalSky/CloudAmbient.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L8)                                            | P+V+VR|                                                                                |
|   t42  |       |              `Texture2D<float>`              |                TexPreWaterDepth                |                                         [ViewAtmosphere/Composite.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Composite.cs.hlsl#L18)                                         | P+V+VR|                                                                                |
|   t43  |       |              `Texture2D<float4>`             |                    IceRmaos                    |                                                [SnowCover/SnowCover.hlsli:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L48)                                                | P+V+VR|                                                                                |
|   t43  |       |              `Texture3D<float4>`             |             TexCloudAmbientSource1             |                                            [PhysicalSky/CloudAmbient.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L9)                                            | P+V+VR|                                                                                |
|   t44  |       |              `Texture2D<float>`              |                     SnowMap                    |                                                [SnowCover/SnowCover.hlsli:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L49)                                                | P+V+VR|                                                                                |
|   t44  |       |              `Texture3D<float4>`             |             TexCloudAmbientSource2             |                                           [PhysicalSky/CloudAmbient.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L10)                                           | P+V+VR|                                                                                |
|   t45  |       |              `Texture3D<float4>`             |              TexCloudAmbientSweep              |                                           [PhysicalSky/CloudAmbient.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L11)                                           | P+V+VR|                                                                                |
|   t46  |       |           `StructuredBuffer<uint>`           |               LandscapeMaterials               |                                               [SnowCover/SnowCover.hlsli:245](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowCover/SnowCover.hlsli#L245)                                               | P+V+VR|                                                                                |
|   t46  |       |              `Texture2D<float4>`             |          TexCloudAmbientPreviousLayout         |                                           [PhysicalSky/CloudAmbient.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L12)                                           | P+V+VR|                                                                                |
|   t47  |       |              `Texture2D<float>`              |                    NearEntry                   |                                                 [Common/WindowShadow.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindowShadow.hlsli#L6)                                                 | P+V+VR|                                                                                |
|   t47  |       |              `Texture2D<float4>`             |             TexCloudAmbientBoundary            |                                           [PhysicalSky/CloudAmbient.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L13)                                           | P+V+VR|                                                                                |
|   t48  |       |              `Texture2D<float>`              |                    FarEntry                    |                                                 [Common/WindowShadow.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindowShadow.hlsli#L7)                                                 | P+V+VR|                                                                                |
|   t48  |       |              `Texture2D<float4>`             |              TexCloudAmbientLayout             |                                           [PhysicalSky/CloudAmbient.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L14)                                           | P+V+VR|                                                                                |
|   t49  |       |              `Texture2D<float>`              |                  DistantEntry                  |                                                 [Common/WindowShadow.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindowShadow.hlsli#L8)                                                 | P+V+VR|                                                                                |
|   t49  |       |              `Texture3D<float4>`             |             TexCloudAmbientSource3             |                                           [PhysicalSky/CloudAmbient.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L15)                                           | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint2>`          |                   ActiveTiles                  |                                          [PhysicalBlood/WaterBloodCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L14)                                          | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  ApertureField                 |                               [PostProcessing/PhysicalLensFlare/beam.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L12)                               | P+V+VR|                                                                                |
|   t5   |       |               `Texture3D<uint>`              |                CascadeOccupancy1               |               [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L10)               | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |                  DepthHistory                  |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L10)                               | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  DirDiffuseTex                 |                                                 [ISLightingComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L25)                                                 | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<float>`          |               ExposureAdaptation               |                           [PostProcessing/PhysicalLensFlare/exposure.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/exposure.hlsli#L4)                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float2>`             |                   FieldBefore                  |                             [SnowDeformation/SnowDeformationUpdateCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationUpdateCS.hlsl#L13)                             | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  GhostFresnel                  |                               [PostProcessing/PhysicalLensFlare/ghost.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L6)                               | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<float>`          |            GrassTextureNormalLength            |                                                           [RunGrass.hlsl:201](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L201)                                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float2>`             |                   LocalHeight                  |                                          [PhysicalSky/NdfGenerate.cs.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L45)                                          | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float2>`             |                  Masks2Texture                 |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L16)                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                                           [ISApplyVolumetricLighting.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L30)                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |               NormalRoughnessCopy              |                                   [PhysicalBlood/PhysicalBloodShared.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L63)                                   | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  Normals02Tex                  |                                                              [Water.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L390)                                                              | P+V+VR|                                                                                |
|   t5   |       |         `StructuredBuffer<SnowNode>`         |                    Previous                    |                                    [PhysicalSnow/SnowRedistribution.hlsl:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L153)                                    | P+V+VR|                 [Unmatched](#hlsl-snownode-transportstatehlsli)                |
|   t5   |       |              `Texture2D<float2>`             |                 PreviousWeather                |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L29)                                       | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 PreviousWeather                |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L24)                                     | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float3>`             |               ReflectanceTexture               |                                                 [DeferredCompositeCS.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L35)                                                 | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint>`           |                  RenderIndices                 |                      [ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl#L7)                      | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 RestingFlowmap                 |                  [ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli#L15)                  | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |             SSPPNewbornSolidHeight             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L16)                  | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |               SpawnOverheadHeight              |            [ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli#L8)            | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  SurfaceAlbedo                 |                                         [PhysicalSnow/ElevatedSurvey.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L59)                                         | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexCloudHeight                 |                                         [PhysicalSky/Volumetrics.cs.hlsl:163](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L163)                                         | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                   TexCurtains                  |                                                   [RealRain/Curtains.hlsl:75](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L75)                                                   | P+V+VR|                                                                                |
|   t5   |       |              `Texture3D<float4>`             |                 TexDisplayLut3                 |                            [PostProcessing/ColorGrading/colorgrading.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L11)                            | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                TexEnvMaskSampler               |                                                           [Lighting.hlsl:826](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L826)                                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                   TexFarBlur                   |                                          [PostProcessing/DoF/dof.cs.hlsl:136](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L136)                                          | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexFuzzSampler                 |                                                           [RunGrass.hlsl:615](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L615)                                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |              TexLandColor6Sampler              |                                                           [Lighting.hlsl:774](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L774)                                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |               TexLocalExposureLog              |                               [PostProcessing/Composite/composite.ps.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L56)                               | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_B                  |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L16)                            | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                                           [Lighting.hlsl:833](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L833)                                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture3D<float>`              |                 TexShadowVolume                |                                          [PhysicalSky/ShadowAccum.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ShadowAccum.cs.hlsl#L14)                                          | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<uint4>`              |                TexStencilSampler               |                                                            [Utility.hlsl:436](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L436)                                                            | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  TintMask5Tex                  |                                                        [ISAlphaBlend.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L33)                                                        | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint>`           |                   VisibleIDs                   |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:65](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L65)   | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint>`           |               VisibleParticleIDs               |                                  [PhysicalBlood/PhysicalBloodShared.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L100)                                  | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint>`           |               VisibleParticleIDs               |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L64)                                 | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<uint>`           |               VisibleParticleIDs               |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:109](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L109)                                    | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |                WaterHeightField                |      [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L10)      | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    alphaTex                    |                                                        [ISTemporalAA.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L23)                                                        | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    srcPrevY                    |                                                 [ScreenSpaceGI/gi.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L43)                                                 | P+V+VR|                                                                                |
|   t50  |       |               `Texture3D<sh2>`               |              SkylightingProbeArray             |                                            [Skylighting/Skylighting.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/Skylighting.hlsli#L14)                                            | P+V+VR|                                                                                |
|   t50  |       |              `Texture3D<float4>`             |              TexCloudAmbientView0              |                                           [PhysicalSky/CloudAmbient.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L16)                                           | P+V+VR|                                                                                |
|   t51  |       |               `Texture3D<uint>`              |            SkylightingProbeCoverage            |                                            [Skylighting/Skylighting.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/Skylighting.hlsli#L22)                                            | P+V+VR|                                                                                |
|   t51  |       |              `Texture3D<float4>`             |              TexCloudAmbientView1              |                                           [PhysicalSky/CloudAmbient.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L17)                                           | P+V+VR|                                                                                |
|   t52  |       |              `Texture2D<float>`              |             SkylightingZenithDepth             |                                            [Skylighting/Skylighting.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/Skylighting.hlsli#L23)                                            | P+V+VR|                                                                                |
|   t52  |       |              `Texture3D<float4>`             |              TexCloudAmbientView2              |                                           [PhysicalSky/CloudAmbient.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L18)                                           | P+V+VR|                                                                                |
|   t53  |       |              `Texture3D<float>`              |           ShadowVisibilityProbeArray           |                                            [Skylighting/Skylighting.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/Skylighting.hlsli#L28)                                            | P+V+VR|                                                                                |
|   t53  |       |              `Texture3D<float4>`             |              TexCloudAmbientView3              |                                           [PhysicalSky/CloudAmbient.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L19)                                           | P+V+VR|                                                                                |
|   t54  |       |              `Texture2D<float4>`             |            TexCloudHeightBoundsTiles           |                                         [PhysicalSky/Volumetrics.cs.hlsl:175](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L175)                                         | P+V+VR|                                                                                |
|   t54  |       |              `Texture2D<float4>`             |                  TexDirLightTr                 |                                                 [PhysicalSky/Common.hlsli:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L58)                                                 | P+V+VR|                                                                                |
|   t55  |       |              `Texture2D<float4>`             |           TerrainBlendingMaskTexture           |                                     [TerrainBlending/TerrainBlending.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainBlending/TerrainBlending.hlsli#L5)                                     | P+V+VR|                                                                                |
|   t57  |       |      `StructuredBuffer<CloudStormData>`      |                   CloudStorms                  |                                         [PhysicalSky/Volumetrics.cs.hlsl:241](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L241)                                         | P+V+VR|                [Unmatched](#hlsl-cloudstormdata-stormdatahlsli)                |
|   t58  |       |              `Texture2D<float3>`             |                TexDeferredMasks                |                                                           [Lighting.hlsl:869](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L869)                                                           | P+V+VR|                                                                                |
|   t58  |       |              `Texture2D<float4>`             |              TexVolLowStormMotion              |                                         [PhysicalSky/Volumetrics.cs.hlsl:211](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L211)                                         | P+V+VR|                                                                                |
|   t59  |       |             `TextureCube<float4>`            |               TexCubeStormMotion               |                                         [PhysicalSky/Volumetrics.cs.hlsl:212](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L212)                                         | P+V+VR|                                                                                |
|   t59  |       |              `Texture2D<float2>`             |                TexDeferredMasks2               |                                                           [Lighting.hlsl:870](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L870)                                                           | P+V+VR|                                                                                |
|   t6   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |                    Auxiliary                   |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L66)   | P+V+VR|                                                                                |
|   t6   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |                 AuxiliaryState                 |                                 [PhysicalLeaves/PhysicalLeavesShared.hlsl:65](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L65)                                 | P+V+VR|           [Unmatched](#hlsl-ssppparticleauxstate-particlecommonhlsli)          |
|   t6   |       |               `Texture3D<uint>`              |                CascadeOccupancy2               |               [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L11)               | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |              ChainedMotionHistory              |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L11)                               | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |                   CoarseField                  |                               [SnowDeformation/SnowDeformationProbeCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationProbeCS.hlsl#L6)                               | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |                   CoarseField                  |                             [SnowDeformation/SnowDeformationUpdateCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationUpdateCS.hlsl#L14)                             | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 DirSpecularTex                 |                                                 [ISLightingComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L26)                                                 | P+V+VR|                                                                                |
|   t6   |       |          `StructuredBuffer<float4>`          |                   DriftTable                   |                                                    [RealRain/Layers.hlsl:172](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L172)                                                    | P+V+VR|                                                                                |
|   t6   |       |             `TextureCube<float3>`            |                   EnvTexture                   |                                                 [DeferredCompositeCS.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L36)                                                 | P+V+VR|                                                                                |
|   t6   |       |           `StructuredBuffer<uint>`           |                     Events                     |                                    [PhysicalSnow/SnowRedistribution.hlsl:154](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L154)                                    | P+V+VR|                                                                                |
|   t6   |       |                   `Buffer`                   |             InstanceLightingRecords            |                                                           [RunGrass.hlsl:197](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L197)                                                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float>`              |                    LocalMask                   |                                          [PhysicalSky/NdfGenerate.cs.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L46)                                          | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  Normals03Tex                  |                                                              [Water.hlsl:391](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L391)                                                              | P+V+VR|                                                                                |
|   t6   |       |           `StructuredBuffer<uint>`           |                ParticleCounters                |                            [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L8)                            | P+V+VR|                                                                                |
|   t6   |       |          `StructuredBuffer<float4>`          |                    PlanTable                   |                         [PostProcessing/PhysicalLensFlare/planning.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L4)                         | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                PreviousDepthTex                |                                           [ISApplyVolumetricLighting.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L31)                                           | P+V+VR|                                                                                |
|   t6   |       |           `StructuredBuffer<uint>`           |                   RasterQuads                  |                                [PostProcessing/PhysicalLensFlare/beam.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L7)                                | P+V+VR|                                                                                |
|   t6   |       |           `StructuredBuffer<uint>`           |                   RibbonData                   |                                   [PhysicalBlood/PhysicalBloodRibbon.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodRibbon.hlsli#L3)                                   | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float>`              |             SSPPNewbornWaterHeight             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L17)                  | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                                      [ISSAOComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L27)                                                      | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float>`              |                SpawnWaterHeight                |            [ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSpawnOcclusion.hlsli#L9)            | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float3>`             |                TexCloudModeling                |                                         [PhysicalSky/Volumetrics.cs.hlsl:164](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L164)                                         | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |               TexEmissiveSampler               |                                                           [RunGrass.hlsl:617](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L617)                                                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture3D<float4>`             |                TexFinishingLut0                |                            [PostProcessing/ColorGrading/colorgrading.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L12)                            | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 TexGlowSampler                 |                                                           [Lighting.hlsl:836](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L836)                                                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture3D<float2>`             |                TexLuminanceGrid                |                               [PostProcessing/Composite/composite.ps.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L57)                               | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                   TexNearBlur                  |                                          [PostProcessing/DoF/dof.cs.hlsl:137](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L137)                                          | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  TintMask6Tex                  |                                                        [ISAlphaBlend.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L34)                                                        | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  WaterRipples                  |                      [ScreenSpacePhysicalParticles/Core/WaterRipples.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/WaterRipples.hlsli#L6)                      | P+V+VR|                                                                                |
|   t6   |       |               `Texture2D<half>`              |                    srcPrevAo                   |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L19)                                     | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |                   srcPrevCoCg                  |                                                 [ScreenSpaceGI/gi.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L44)                                                 | P+V+VR|                                                                                |
|   t61  |       |              `Texture2D<float4>`             |                    TexTrLut                    |                                                 [PhysicalSky/Common.hlsli:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L53)                                                 | P+V+VR|                                                                                |
|   t62  |       |              `Texture2D<float4>`             |                    TexSvLut                    |                                                 [PhysicalSky/Common.hlsli:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L54)                                                 | P+V+VR|                                                                                |
|   t63  |       |              `Texture3D<float4>`             |                    TexApLut                    |                                                 [PhysicalSky/Common.hlsli:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L55)                                                 | P+V+VR|                                                                                |
|   t65  |       |              `Texture2D<float4>`             |                  WaterCaustics                 |                                          [WaterEffects/WaterCaustics.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/WaterEffects/WaterCaustics.hlsli#L1)                                          | P+V+VR|                                                                                |
|   t66  |       |              `Texture2D<float4>`             |                   TexSkyTail                   |                                                 [PhysicalSky/Common.hlsli:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L59)                                                 | P+V+VR|                                                                                |
|   t67  |       |             `TextureCube<float4>`            |                 TexVolCubeDepth                |                                                [PhysicalSky/Common.hlsli:608](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L608)                                                | P+V+VR|                                                                                |
|   t68  |       |              `Texture2D<float2>`             |            LocalContactShadowTexture           |                              [ScreenSpaceShadows/ScreenSpaceShadows.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/ScreenSpaceShadows.hlsli#L10)                              | P+V+VR|                                                                                |
|   t69  |       |              `Texture2D<float>`              |                   CasterEntry                  |                                                 [Common/WindowShadow.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindowShadow.hlsli#L9)                                                 | P+V+VR|                                                                                |
|   t69  |       |              `Texture2D<float4>`             |                   MeanProfile                  |                                           [PhysicalSky/ShadowVolume.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ShadowVolume.hlsli#L16)                                           | P+V+VR|                                                                                |
|   t7   |       |               `Texture3D<uint>`              |                CascadeOccupancy3               |               [ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldCascade.hlsli#L12)               | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                              [Water.hlsl:392](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L392)                                                              | P+V+VR|                                                                                |
|   t7   |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                                                 [DeferredCompositeCS.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L37)                                                 | P+V+VR|                                                                                |
|   t7   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |           MaintenanceRouteDescriptors          |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L24)      | P+V+VR|           [Unmatched](#hlsl-sspproutedescriptor-particlecommonhlsli)           |
|   t7   |       |           `StructuredBuffer<uint>`           |                  MaterialBins                  |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L67)   | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float>`              |                RippleWaterHeight               |                                           [PhysicalBlood/WaterBloodCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L5)                                           | P+V+VR|                                                                                |
|   t7   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |                RouteDescriptors                |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L12)                | P+V+VR|                                                                                |
|   t7   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |           SSPPNewbornRouteDescriptors          |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L18)                  | P+V+VR|                                                                                |
|   t7   |       |    `StructuredBuffer<SSPPRouteDescriptor>`   |              SSPPRouteDescriptors              |                   [ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli#L6)                   | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  ShadowMaskTex                 |                                                 [ISLightingComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L27)                                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float>`              |               TexBlurredLuminance              |                               [PostProcessing/Composite/composite.ps.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L58)                               | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |             TexDisplacementSampler             |                                                           [RunGrass.hlsl:619](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L619)                                                           | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                 TexDropSkyLight                |                                                   [RealRain/Curtains.hlsl:76](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L76)                                                   | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                 TexDropSkyLight                |                                                    [RealRain/Layers.hlsl:173](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L173)                                                    | P+V+VR|                                                                                |
|   t7   |       |              `Texture3D<float4>`             |                TexFinishingLut1                |                            [PostProcessing/ColorGrading/colorgrading.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L13)                            | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                                            [Utility.hlsl:438](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L438)                                                            | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |               TexPostSmoothInput               |                                          [PostProcessing/DoF/dof.cs.hlsl:138](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L138)                                          | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  TintMask7Tex                  |                                                        [ISAlphaBlend.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L35)                                                        | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                srcPrevGISpecular               |                                                 [ScreenSpaceGI/gi.cs.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L45)                                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<half4>`              |                   srcPrevIlY                   |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L21)                                     | P+V+VR|                                                                                |
|   t70  |       |              `Texture2D<float4>`             |            TexCloudDiffuseTransport            |                                                [PhysicalSky/Common.hlsli:773](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Common.hlsli#L773)                                                | P+V+VR|                                                                                |
|   t70  |       |              `Texture2D<float4>`             |               TexPrecipOcclusion               |                                      [WetnessEffects/WetnessEffects.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/WetnessEffects/WetnessEffects.hlsli#L15)                                      | P+V+VR|                                                                                |
|   t71  |       |              `Texture2D<float4>`             |               TexSkinExtraSampler              |                                                           [Lighting.hlsl:874](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L874)                                                           | P+V+VR|                                                                                |
|   t72  |       |              `Texture2D<float4>`             |               TexSkinDetailNormal              |                                                          [Skin/Skin.hlsli:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skin/Skin.hlsli#L40)                                                          | P+V+VR|                                                                                |
|   t73  |       |              `Texture2D<float>`              |                 TexTangentShift                |                                                          [Hair/Hair.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Hair/Hair.hlsli#L13)                                                          | P+V+VR|                                                                                |
|   t74  |       |              `Texture2D<float4>`             |              TexSkinWetnessSampler             |                                                           [Lighting.hlsl:875](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L875)                                                           | P+V+VR|                                                                                |
|   t75  |       |              `Texture2D<float4>`             |                  FilteredMask                  |                                              [LODShadows/LODShadows.hlsli:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L58)                                              | P+V+VR|                                                                                |
|   t76  |       |               `Texture2D<sh2>`               |                  EnvIBLTexture                 |                                                            [IBL/IBL.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/IBL.hlsli#L28)                                                            | P+V+VR|                                                                                |
|   t76  |       |              `Texture3D<float4>`             |                   NoiseVoxel                   |                                         [PhysicalSky/Volumetrics.cs.hlsl:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L162)                                         | P+V+VR|                                                                                |
|   t77  |       |               `Texture2D<sh2>`               |                  SkyIBLTexture                 |                                                            [IBL/IBL.hlsli:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/IBL.hlsli#L29)                                                            | P+V+VR|                                                                                |
|   t77  |       |      `StructuredBuffer<VoxelCloudData>`      |                   VoxelClouds                  |                                             [PhysicalSky/CloudVoxel.hlsli:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudVoxel.hlsli#L44)                                             | P+V+VR|                [Unmatched](#hlsl-voxelclouddata-cloudvoxelhlsli)               |
|   t78  |       |             `TextureCube<float4>`            |             StaticDiffuseIBLTexture            |                                                            [IBL/IBL.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/IBL.hlsli#L30)                                                            | P+V+VR|                                                                                |
|   t79  |       |             `TextureCube<float4>`            |            StaticSpecularIBLTexture            |                                                            [IBL/IBL.hlsli:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/IBL.hlsli#L31)                                                            | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float>`              |                   BaseHeight                   |                      [SnowDeformation/SnowDeformationHeightOverlayCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationHeightOverlayCS.hlsl#L13)                      | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                   FlowMapTex                   |                                                              [Water.hlsl:393](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L393)                                                              | P+V+VR|                                                                                |
|   t8   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |             ParticleAuxiliaryState             |        [ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl#L6)        | P+V+VR|                                                                                |
|   t8   |       |   `StructuredBuffer<SSPPParticleAuxState>`   |             ParticleAuxiliaryState             |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L20)              | P+V+VR|                                                                                |
|   t8   |       |          `StructuredBuffer<float4>`          |                PointLightBuffer                |                                    [PhysicalSnow/PhysicalSnowShared.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L111)                                    | P+V+VR|                                                                                |
|   t8   |       |          `StructuredBuffer<float4>`          |                PointLightBuffer                |   [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L68)   | P+V+VR|                                                                                |
|   t8   |       |   `StructuredBuffer<SSPPSimulationProfile>`  |          SSPPNewbornSimulationProfiles         |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L19)                  | P+V+VR|                                                                                |
|   t8   |       |        `StructuredBuffer<ForceSource>`       |                     Sources                    |               [ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl#L15)               | P+V+VR|              [Unmatched](#hlsl-forcesource-windfieldupdatecshlsl)              |
|   t8   |       |              `Texture2D<float4>`             |                  TexBokehShape                 |                                          [PostProcessing/DoF/dof.cs.hlsl:139](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L139)                                          | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexCloudAtmosphereMs              |                                         [PhysicalSky/Volumetrics.cs.hlsl:165](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L165)                                         | P+V+VR|                                                                                |
|   t8   |       |              `Texture3D<float4>`             |                TexFinishingLut2                |                            [PostProcessing/ColorGrading/colorgrading.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L14)                            | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexLandNormal2Sampler             |                                                           [Lighting.hlsl:776](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L776)                                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                 TexLayerSampler                |                                                           [Lighting.hlsl:842](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L842)                                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexProjNormalSampler              |                                                           [Lighting.hlsl:844](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L844)                                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float>`              |                 TexZenithDepth                 |                                                    [RealRain/Layers.hlsl:176](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L176)                                                    | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                  TintMask8Tex                  |                                                        [ISAlphaBlend.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L36)                                                        | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float2>`             |                    srcNormal                   |                                                 [ScreenSpaceGI/gi.cs.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L46)                                                 | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<half2>`              |                  srcPrevIlCoCg                 |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L22)                                     | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |           TexLandDisplacement0Sampler          |                                                           [Lighting.hlsl:791](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L791)                                                           | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |               TexRaindropNormals               |                                                           [Particle.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L385)                                                           | P+V+VR|                                                                                |
|   t81  |       |              `Texture2D<float4>`             |           TexLandDisplacement1Sampler          |                                                           [Lighting.hlsl:792](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L792)                                                           | P+V+VR|                                                                                |
|   t81  |       |              `Texture2D<float4>`             |                  TexRainScene                  |                                                           [Particle.hlsl:386](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L386)                                                           | P+V+VR|                                                                                |
|   t82  |       |              `Texture2D<float4>`             |           TexLandDisplacement2Sampler          |                                                           [Lighting.hlsl:793](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L793)                                                           | P+V+VR|                                                                                |
|   t82  |       |              `Texture2D<float>`              |                  TexRainDepth                  |                                                           [Particle.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L387)                                                           | P+V+VR|                                                                                |
|   t83  |       |              `Texture2D<float4>`             |           TexLandDisplacement3Sampler          |                                                           [Lighting.hlsl:794](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L794)                                                           | P+V+VR|                                                                                |
|   t84  |       |              `Texture2D<float4>`             |           TexLandDisplacement4Sampler          |                                                           [Lighting.hlsl:795](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L795)                                                           | P+V+VR|                                                                                |
|   t85  |       |              `Texture2D<float4>`             |           TexLandDisplacement5Sampler          |                                                           [Lighting.hlsl:796](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L796)                                                           | P+V+VR|                                                                                |
|   t87  |       |              `Texture2D<float4>`             |              TexLandRMAOS2Sampler              |                                                           [Lighting.hlsl:799](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L799)                                                           | P+V+VR|                                                                                |
|   t87  |       |               `Texture2D<uint>`              |                  TexUpperTiles                 |                                         [PhysicalSky/UpperCloudTiles.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/UpperCloudTiles.hlsli#L4)                                         | P+V+VR|                                                                                |
|   t88  |       |              `Texture2D<float4>`             |              TexLandRMAOS3Sampler              |                                                           [Lighting.hlsl:800](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L800)                                                           | P+V+VR|                                                                                |
|   t88  |       |               `Texture2D<uint>`              |                  TexStormTiles                 |                                           [PhysicalSky/CloudDispatch.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudDispatch.hlsli#L6)                                           | P+V+VR|                                                                                |
|   t89  |       |              `Texture2D<float2>`             |              TexCloudWeatherBounds             |                                         [PhysicalSky/Volumetrics.cs.hlsl:176](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L176)                                         | P+V+VR|                                                                                |
|   t89  |       |              `Texture2D<float4>`             |              TexLandRMAOS4Sampler              |                                                           [Lighting.hlsl:801](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L801)                                                           | P+V+VR|                                                                                |
|   t9   |       |          `StructuredBuffer<float4>`          |                   Appearance                   |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L12)              | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                FlowMapNormalsTex               |                                                              [Water.hlsl:394](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L394)                                                              | P+V+VR|                                                                                |
|   t9   |       |      `StructuredBuffer<NativeParticle>`      |                     Imports                    |[ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl#L15)| P+V+VR|          [Unmatched](#hlsl-nativeparticle-nativeparticlenewborncshlsl)         |
|   t9   |       |              `Texture2D<float>`              |                  TerrainHeight                 |                      [SnowDeformation/SnowDeformationHeightOverlayCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationHeightOverlayCS.hlsl#L14)                      | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |               TexBackLightSampler              |                                                           [Lighting.hlsl:847](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L847)                                                           | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float2>`             |                TexCirrusWeather                |                                         [PhysicalSky/Volumetrics.cs.hlsl:166](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L166)                                         | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float>`              |                   TexCoCHalf                   |                                          [PostProcessing/DoF/dof.cs.hlsl:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L140)                                          | P+V+VR|                                                                                |
|   t9   |       |              `Texture3D<float4>`             |                TexFinishingLut3                |                            [PostProcessing/ColorGrading/colorgrading.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L15)                            | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |              TexLandNormal3Sampler             |                                                           [Lighting.hlsl:777](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L777)                                                           | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                  TintMask9Tex                  |                                                        [ISAlphaBlend.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L37)                                                        | P+V+VR|                                                                                |
|   t9   |       |        `StructuredBuffer<TrailCurve>`        |                   TrailCurves                  |                   [PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl#L24)                   | P+V+VR|      [Unmatched](#hlsl-trailcurve-physicalbloodweaponemitternewborncshlsl)     |
|   t9   |       |              `Texture2D<half4>`              |                srcPrevGISpecular               |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L23)                                     | P+V+VR|                                                                                |
|   t90  |       |              `Texture2D<float4>`             |             TexCloudAmbientPartial             |                                         [PhysicalSky/Volumetrics.cs.hlsl:424](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L424)                                         | P+V+VR|                                                                                |
|   t90  |       |              `Texture2D<float4>`             |              TexLandRMAOS5Sampler              |                                                           [Lighting.hlsl:802](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L802)                                                           | P+V+VR|                                                                                |
|   t90  |       |              `Texture2D<float2>`             |                TexLightningTrace               |                                         [PhysicalSky/Volumetrics.cs.hlsl:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L177)                                         | P+V+VR|                                                                                |
|   t91  |       |              `Texture2D<float4>`             |              TexLandRMAOS6Sampler              |                                                           [Lighting.hlsl:803](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L803)                                                           | P+V+VR|                                                                                |
|   t91  |       |              `Texture2D<float2>`             |               TexLightningHistory              |                                         [PhysicalSky/Volumetrics.cs.hlsl:178](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L178)                                         | P+V+VR|                                                                                |
|   t92  |       |              `Texture2D<float4>`             |              TexLandTHDisp0Sampler             |                                                           [Lighting.hlsl:782](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L782)                                                           | P+V+VR|                                                                                |
|   t92  |       |             `TextureCube<float2>`            |              TexLightningCubeTrace             |                                         [PhysicalSky/Volumetrics.cs.hlsl:179](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L179)                                         | P+V+VR|                                                                                |
|   t93  |       |              `Texture2D<float4>`             |              TexLandTHDisp1Sampler             |                                                           [Lighting.hlsl:783](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L783)                                                           | P+V+VR|                                                                                |
|   t93  |       |             `TextureCube<float2>`            |             TexLightningCubeHistory            |                                         [PhysicalSky/Volumetrics.cs.hlsl:180](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L180)                                         | P+V+VR|                                                                                |
|   t94  |       |     `StructuredBuffer<LightningSegment>`     |                LightningSegments               |                                           [PhysicalSky/LightningView.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L9)                                           | P+V+VR|             [Unmatched](#hlsl-lightningsegment-lightningviewhlsli)             |
|   t94  |       |              `Texture2D<float4>`             |              TexLandTHDisp2Sampler             |                                                           [Lighting.hlsl:784](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L784)                                                           | P+V+VR|                                                                                |
|   t95  |       |             `TextureCube<float2>`            |            LightningResolvedCubeMask           |                                          [PhysicalSky/LightningView.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L12)                                          | P+V+VR|                                                                                |
|   t95  |       |              `Texture2D<float2>`             |              LightningResolvedMask             |                                          [PhysicalSky/LightningView.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L11)                                          | P+V+VR|                                                                                |
|   t95  |       |              `Texture2D<float4>`             |              TexLandTHDisp3Sampler             |                                                           [Lighting.hlsl:785](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L785)                                                           | P+V+VR|                                                                                |
|   t96  |       |              `Texture2D<float2>`             |            PhysicalBloodWaterDensity           |                                           [PhysicalBlood/WaterBlood.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBlood.hlsli#L12)                                           | P+V+VR|                                                                                |
|   t96  |       |              `Texture2D<float4>`             |              TexLandTHDisp4Sampler             |                                                           [Lighting.hlsl:786](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L786)                                                           | P+V+VR|                                                                                |
|   t97  |       |              `Texture2D<float4>`             |            PhysicalBloodPigmentAtlas           |                                           [PhysicalBlood/WaterBlood.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBlood.hlsli#L13)                                           | P+V+VR|                                                                                |
|   t97  |       |              `Texture2D<float4>`             |              TexLandTHDisp5Sampler             |                                                           [Lighting.hlsl:787](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L787)                                                           | P+V+VR|                                                                                |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                                              [Common/ShadowSampling.hlsli:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ShadowSampling.hlsli#L41)                                              | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-shadowsamplinghlsli)       |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                                               [PhysicalSky/ApShadow.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ApShadow.hlsli#L27)                                               | P+V+VR|           [Unmatched](#hlsl-directionalshadowlightdata-apshadowhlsli)          |
|   t99  |       |              `Texture2D<float4>`             |                TexMiddleWeather                |                                                [PhysicalSky/MidCloud.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloud.hlsli#L8)                                                | P+V+VR|                                                                                |
|   t99  |       |              `Texture2D<float4>`             |                     Weather                    |                                        [PhysicalSky/MidCloudBounds.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudBounds.cs.hlsl#L1)                                        | P+V+VR|                                                                                |
|   u0   |       |                   `Buffer`                   |                      Args                      |                                  [GrassOptimizations/GrassCullingCS.hlsl:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L134)                                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                     Before                     |                                [SnowDeformation/SnowDeformationCopyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationCopyCS.hlsl#L8)                                | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                      Bins                      |    [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L12)    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     Blanket                    |                             [SnowDeformation/SnowDeformationBlanketCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationBlanketCS.hlsl#L7)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |               BlendedDepthTexture              |                                           [TerrainBlending/DepthBlend.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainBlending/DepthBlend.hlsl#L3)                                           | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<Source>`         |                   Candidates                   |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L12)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |               CategoryMaskOutput               |                            [Upscaling/NeuralRendering/CategoryMaskCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/CategoryMaskCS.hlsl#L16)                            | P+V+VR|                                                                                |
|   u0   |       |           `StructuredBuffer<uint3>`          |                      Cells                     |                                       [InteriorSun/PhysicalOpenings.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L327)                                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   ColorInOut                   |                                            [Upscaling/ClearHMDMaskCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/ClearHMDMaskCS.hlsl#L19)                                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |            ConservativeDepthTexture            |                [ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl#L3)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   Deformation                  |                                    [GrassCollision/CollisionUpdateCS.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L42)                                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                                    [ISVolumetricLightingAccumulateCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L17)                                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                                       [ISVolumetricLightingRaymarchCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingRaymarchCS.hlsl#L2)                                       | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint2>`         |                    Deposits                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:222](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L222)                    | P+V+VR|                                                                                |
|   u0   |       |               `RWBuffer<float>`              |                     Depths                     |                               [SnowDeformation/SnowDeformationProbeCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationProbeCS.hlsl#L8)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Dest                      |                                                 [Upscaling/RCAS/RCAS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/RCAS/RCAS.hlsl#L39)                                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                DestinationDepth                |                             [Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl#L2)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     DstTex                     |                             [Upscaling/FoveatedRender/SubrectBlendCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectBlendCS.hlsl#L23)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     DstTex                     |                           [Upscaling/FoveatedRender/SubrectStretchCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectStretchCS.hlsl#L26)                           | P+V+VR|                                                                                |
|   u0   |       |  `RWStructuredBuffer<SSPPParticleReference>` |             DynamicDestinationArena            |        [ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleProfileReclassifyCS.hlsl#L8)        | P+V+VR|                                                                                |
|   u0   |       |  `RWStructuredBuffer<SSPPParticleReference>` |             DynamicDestinationArena            |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L8)               | P+V+VR|                                                                                |
|   u0   |       |  `RWStructuredBuffer<SSPPPersistentEmitter>` |                  EmitterStates                 |           [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl#L4)           | P+V+VR|       [Unmatched](#hlsl-sspppersistentemitter-particleemittercommonhlsli)      |
|   u0   |       |  `RWStructuredBuffer<SSPPPersistentEmitter>` |                  EmitterStates                 |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L6)            | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint4>`         |                   EyeResults                   |                                                 [VR/DynamicNearClipCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/DynamicNearClipCS.hlsl#L5)                                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                      Field                     |                             [SnowDeformation/SnowDeformationUpdateCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationUpdateCS.hlsl#L17)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                      Focus                     |                         [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L16)                         | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     FreeIDs                    |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L6)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                GainHistoryOutput               |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L14)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     Ground                     |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L51)               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    HDROutput                   |                                              [HDRDisplay/HDROutputCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/HDROutputCS.hlsl#L13)                                              | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                       HiZ                      |                                                [Common/HiZ/GrassHiZCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L8)                                                | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<sh2>`              |                   IBLTexture                   |                                                     [IBL/DiffuseIBLCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/DiffuseIBLCS.hlsl#L8)                                                     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Image                     |             [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L13)             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Image                     |                          [PostProcessing/PhysicalLensImaging/image.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L5)                          | P+V+VR|                                                                                |
|   u0   |       |                   `Buffer`                   |                IndirectArguments               |                     [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L5)                     | P+V+VR|                                                                                |
|   u0   |       |                   `Buffer`                   |                IndirectArguments               |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L8)             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |            IntegratedLightScattering           |                      [ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L2)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |               IntegratedLuminance              |                                          [ViewAtmosphere/Integrate.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Integrate.cs.hlsl#L9)                                          | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                   LightOutput                  |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L26)                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                 LightScattering                |                  [ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L8)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    LowColor                    |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L21)                                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     MainRW                     |                                                 [DeferredCompositeCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L22)                                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     MainRW                     |                                         [ViewAtmosphere/Composite.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Composite.cs.hlsl#L19)                                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     MainRW                     |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L31)                                 | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                     MaskRW                     |                            [VRStereoOptimizations/UnrepairableMaskCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/UnrepairableMaskCS.hlsl#L10)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                  MediumSource                  |                                   [ViewAtmosphere/LightScattering.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L14)                                   | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                MixedWaterSources               |                              [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L4)                              | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                MixedWaterSources               |                              [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L7)                              | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                  ModeTextureRW                 |                                     [VRStereoOptimizations/StencilCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/StencilCS.hlsl#L24)                                     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  MotionOutput                  |                             [Upscaling/NeuralRendering/MotionOffsetCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/MotionOffsetCS.hlsl#L2)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  MotionTexture                 |                             [PostProcessing/Border/border\_clear\_mv.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border_clear_mv.cs.hlsl#L7)                             | P+V+VR|                                                                                |
|   u0   |       |        `RWStructuredBuffer<SnowNode>`        |                      Next                      |                                    [PhysicalSnow/SnowRedistribution.hlsl:530](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L530)                                    | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture3D<uint>`             |                    Occupancy                   |                  [ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl#L4)                  | P+V+VR|                                                                                |
|   u0   |       |        `RWStructuredBuffer<Exchange>`        |                     Offers                     |                                    [PhysicalSnow/SnowRedistribution.hlsl:156](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L156)                                    | P+V+VR|               [Unmatched](#hlsl-exchange-snowredistributionhlsl)               |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutColor                    |                                    [PhysicalSky/CloudCrossSection.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L17)                                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                                          [ISVolumetricLightingBlurHCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L7)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                                          [ISVolumetricLightingBlurVCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L7)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     Output                     |                                                   [TexturePreview.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TexturePreview.cs.hlsl#L16)                                                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     Output                     |                                             [PhysicalSky/NdfNoise.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfNoise.cs.hlsl#L22)                                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     Output                     |               [ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl#L2)               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     Output                     |                      [ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl#L4)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                     Output                     |                                   [ScreenSpaceShadows/LocalContactCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L28)                                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     Output                     |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L17)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputDensity                 |                                          [PhysicalBlood/WaterBloodCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L15)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputHeight                  |                                          [PhysicalSky/NdfGenerate.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L48)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   OutputMask                   |                                            [LODShadows/FilterMask.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L12)                                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   OutputPhase                  |                                         [PhysicalSky/DiskPhaseLut.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/DiskPhaseLut.cs.hlsl#L10)                                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputRW                    |                             [SubsurfaceScattering/DiffuseExtractionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L1)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputRW                    |                                                    [VR/StereoBlendCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/StereoBlendCS.hlsl#L21)                                                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputRW                    |                                                  [VR/VRPostProcessCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L18)                                                  | P+V+VR|                                                                                |
|   u0   |       |        `RWStructuredBuffer<RayOutput>`       |                   OutputRays                   |                         [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L31)                         | P+V+VR|                    [Unmatched](#hlsl-rayoutput-tracecshlsl)                    |
|   u0   |       |      `RWStructuredBuffer<SnowTerminal>`      |                   OutputSnow                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L13)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputTex                   |                                               [Screenshot/CompositeCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Screenshot/CompositeCS.hlsl#L3)                                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputTex                   |                  [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L21)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutputTexture                 |                                       [Effects11/BlurVolumetricRaysCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/BlurVolumetricRaysCS.hlsl#L5)                                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                                          [Effects11/ColorCorrectionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ColorCorrectionCS.hlsl#L8)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                                      [PostProcessing/Border/border.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L8)                                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                               [PostProcessing/LensFlare/lensflare.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L12)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                                       [VolumetricShadows/BlurShadowCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VolumetricShadows/BlurShadowCS.hlsl#L6)                                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                                 [VolumetricShadows/DownsampleShadowCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VolumetricShadows/DownsampleShadowCS.hlsl#L3)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                 OutputVelocity                 |               [ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl#L17)               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputWeather                 |                                       [PhysicalSky/CirrusGenerate.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L31)                                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputWeather                 |                                     [PhysicalSky/MidCloudGenerate.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L26)                                     | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                   PlanStatus                   |                         [PostProcessing/PhysicalLensFlare/planning.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L5)                         | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint2>`         |                  PlannedTiles                  |                                          [PhysicalBlood/WaterBloodCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L11)                                          | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                   PositionAge                  |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L29)      | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                   PositionAge                  |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L14)                | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                   PositionAge                  |               [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L9)               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                 PressureOutput0                |         [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L5)         | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                RWBufferHistogram               |                   [PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L12)                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |             RWCloudAmbientBoundary             |                                           [PhysicalSky/CloudAmbient.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L27)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float2>`            |              RWCloudAmbientDensity             |                                           [PhysicalSky/CloudAmbient.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L25)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |             RWCloudAmbientLighting             |                                           [PhysicalSky/CloudAmbient.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L24)                                           | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<sh2>`              |                RWCloudAmbientSH                |                                         [PhysicalSky/Volumetrics.cs.hlsl:392](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L392)                                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |               RWCloudAmbientSweep              |                                           [PhysicalSky/CloudAmbient.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L26)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |               RWCloudAmbientView0              |                                           [PhysicalSky/CloudAmbient.hlsli:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L20)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                RWCloudShadowMean               |                                        [PhysicalSky/Volumetrics.cs.hlsl:1768](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L1768)                                        | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                      RWLUT                     |                           [PostProcessing/ColorGrading/colorgrading.hlsl:991](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L991)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                 RWShadowVolume                 |                                         [PhysicalSky/Volumetrics.cs.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L387)                                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexAperture                 |                            [PostProcessing/PhysicalGlare/aperture.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L27)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexAperture                 |                             [PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L4)                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexColor                   |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L35)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexComplex                  |                           [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L34)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_R                   |                           [PostProcessing/PhysicalGlare/threshold.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L14)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                 RWTexHorizontal                |              [PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L13)              | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                RWTexNeighborMax                |                [PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L14)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    RWTexOut                    |                                          [PostProcessing/DoF/dof.cs.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L124)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    RWTexOut                    |                    [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L19)                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexOutput                  |                                               [PhysicalSky/LutGen.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LutGen.cs.hlsl#L21)                                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                   RWTexOutput                  |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L50)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexOutput                  |                           [PostProcessing/PhysicalGlare/composite.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L24)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexOutput                  |                                 [PostProcessing/PhysicalGlare/fft.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/fft.cs.hlsl#L17)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_R                   |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L25)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexPacked                  |                                 [PostProcessing/PhysicalGlare/pack.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/pack.cs.hlsl#L7)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_R                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L18)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |               RWTexShadowHeights               |                                       [TerrainShadows/ShadowUpdate.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainShadows/ShadowUpdate.cs.hlsl#L2)                                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     RWTexTr                    |                                         [PhysicalSky/Volumetrics.cs.hlsl:383](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L383)                                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  RWTexVertical                 |                [PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L13)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                 RWUpperSunDepth                |                                             [PhysicalSky/UpperCloud.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/UpperCloud.hlsli#L23)                                             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  ReactiveMask                  |                                          [Upscaling/EncodeTexturesCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L15)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |               ReflectionLuminance              |                                        [ViewAtmosphere/Reflection.cs.hlsl:85](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Reflection.cs.hlsl#L85)                                        | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<sh2>`              |                 ReflectionSkySH                |                                        [ViewAtmosphere/Reflection.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Reflection.cs.hlsl#L18)                                        | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<Region>`         |                     Regions                    |                                        [InteriorSun/PhysicalOpenings.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L45)                                        | P+V+VR|                 [Unmatched](#hlsl-region-physicalopeningshlsl)                 |
|   u0   |       |                   `Buffer`                   |                    Requests                    |                              [ExtendedMaterials/TerrainVTFeedback.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/TerrainVTFeedback.cs.hlsl#L18)                              | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    Response                    |                                                   [GrassWindSpringCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassWindSpringCS.hlsl#L10)                                                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                    Response                    |                                                    [TreeWindSpringCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWindSpringCS.hlsl#L13)                                                    | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     Result                     |                                   [GrassOptimizations/DetectComplexCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/DetectComplexCS.hlsl#L2)                                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     Result                     |                                       [InteriorSun/PhysicalOpenings.hlsl:138](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L138)                                       | P+V+VR|                                                                                |
|   u0   |       |      `RWStructuredBuffer<SurveySample>`      |                     Result                     |                                         [PhysicalSnow/ElevatedSurvey.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L61)                                         | P+V+VR|               [Unmatched](#hlsl-surveysample-elevatedsurveyhlsl)               |
|   u0   |       |         `RWStructuredBuffer<float4>`         |             SSPPNewbornPositionAge             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L21)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      SSSRW                     |                                  [SubsurfaceScattering/SeparableSSSCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SeparableSSSCS.hlsl#L1)                                  | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                    ScatterRW                   |                                [VRStereoOptimizations/DepthScatterCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/DepthScatterCS.hlsl#L13)                                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Scene                     |                                            [Upscaling/CompositeRainCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CompositeRainCS.hlsl#L6)                                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   SceneColor                   |                                    [LinearLighting/SceneGammaDecodeCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LinearLighting/SceneGammaDecodeCS.hlsl#L5)                                    | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                     Scratch                    |                                  [ExtendedMaterials/HeightPyramid.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/HeightPyramid.cs.hlsl#L27)                                  | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<uint>`             |                     Scratch                    |                                       [LightLimitFix/ShadowDepthWarp.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthWarp.hlsl#L26)                                       | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     Scratch                    |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L8)                  | P+V+VR|                                                                                |
|   u0   |       |        `RWStructuredBuffer<Exchange>`        |                     Shaped                     |                                    [PhysicalSnow/SnowRedistribution.hlsl:362](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L362)                                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                   SolidHeight                  |                      [SnowDeformation/SnowDeformationHeightOverlayCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationHeightOverlayCS.hlsl#L15)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     SpdMip1                    |                                                      [Common/HiZ/SPD.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L31)                                                      | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                   SplatState                   |                            [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L9)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  StandardDepth                 |                                            [Effects11/StandardDepthCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/StandardDepthCS.hlsl#L2)                                            | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float2>`         |                 TileDepthRange                 |                                  [LightLimitFix/ShadowDepthPyramidCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthPyramidCS.hlsl#L15)                                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      UITex                     |                                            [HDRDisplay/UIBrightnessCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/UIBrightnessCS.hlsl#L8)                                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                    VBufferA                    |                         [ExponentialHeightFog/VolumetricFogMaterialCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogMaterialCS.hlsl#L4)                         | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |               WaveBoundaryOutput               |            [PostProcessing/PhysicalLensImaging/diffraction\_boundary.hlsli:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_boundary.hlsli#L87)            | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                WaveSourceOutput                |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L13)           | P+V+VR|                                                                                |
|   u0   |       |       `RWStructuredBuffer<ClusterAABB>`      |                    clusters                    |                                     [LightLimitFix/ClusterBuildingCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterBuildingCS.hlsl#L28)                                     | P+V+VR|                   [Unmatched](#hlsl-clusteraabb-commonhlsli)                   |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     demand                     |                                        [LightLimitFix/ShadowDemandCS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L33)                                        | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                      outAo                     |                                          [ScreenSpaceGI/reproject.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L26)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                      outAo                     |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L24)                                         | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<half>`             |                      outAo                     |                                           [ScreenSpaceGI/upsample.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L12)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                    outDepth0                   |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L20)                                    | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture3D<sh2>`              |                  outProbeArray                 |                                          [Skylighting/UpdateProbesCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L25)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                  outRadiance0                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L20)                                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                outRadianceDisocc               |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L28)                                     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    tex\_noise                   |                                            [Common/Glints/noisegen.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Glints/noisegen.cs.hlsl#L1)                                            | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                    Activity                    |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L24)                   | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                    Activity                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:223](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L223)                    | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |                    Arguments                   |    [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L13)    | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                      Atlas                     |                      [PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L16)                      | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |               DepthHistoryOutput               |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L15)                               | P+V+VR|                                                                                |
|   u1   |       |    `RWStructuredBuffer<SSPPBurstRequest>`    |                  FrameRequests                 |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L7)            | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                   GhostTiles                   |                     [PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L7)                     | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                   GhostTiles                   |                          [PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L5)                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float4>`            |             IntegratedTransmittance            |                                         [ViewAtmosphere/Integrate.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Integrate.cs.hlsl#L10)                                         | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                    LowDepth                    |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L22)                                  | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                    MotionRW                    |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L32)                                 | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                  MotionTexture                 |                                      [PostProcessing/Border/border.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L9)                                      | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |           NormalTAAMaskSpecularMaskRW          |                                                 [DeferredCompositeCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L23)                                                 | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                     OutRays                    |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L17)                           | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture1D<uint>`             |                 OutputActivity                 |                                          [PhysicalBlood/WaterBloodCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L16)                                          | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |                   OutputArgs                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L14)                                 | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                 OutputModeling                 |                                          [PhysicalSky/NdfGenerate.cs.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L49)                                          | P+V+VR|                                                                                |
|   u1   |       |  `RWStructuredBuffer<SSPPParticleReference>` |                OutputReferences                |                  [ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleReorderCS.hlsl#L9)                  | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                    Overhead                    |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L52)               | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint4>`         |                ParticleMetadata                |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L7)                | P+V+VR|                                                                                |
|   u1   |       |  `RWStructuredBuffer<SSPPParticleReference>` |           PersistentDestinationArenaA          |               [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L9)               | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |                   PlannedArgs                  |                                          [PhysicalBlood/WaterBloodCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L12)                                          | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |              PreparationArguments              |                     [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L6)                     | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float>`             |                 PressureOutput1                |         [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L6)         | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<float>`         |               RWBufferAdaptation               |                   [PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L13)                   | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |              RWCloudAmbientLayout              |                                           [PhysicalSky/CloudAmbient.hlsli:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L29)                                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |              RWCloudAmbientPartial             |                                         [PhysicalSky/Volumetrics.cs.hlsl:423](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L423)                                         | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float4>`            |              RWCloudAmbientSource              |                                           [PhysicalSky/CloudAmbient.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L28)                                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float4>`            |               RWCloudAmbientView1              |                                           [PhysicalSky/CloudAmbient.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L21)                                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                     RWFocus                    |                                          [PostProcessing/DoF/dof.cs.hlsl:125](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L125)                                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                 RWTexDirLightTr                |                                               [PhysicalSky/LutGen.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LutGen.cs.hlsl#L23)                                               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_G                   |                           [PostProcessing/PhysicalGlare/threshold.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L15)                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                    RWTexLum                    |                                         [PhysicalSky/Volumetrics.cs.hlsl:384](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L384)                                         | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float2>`            |               RWTexLuminanceGrid               |                       [PostProcessing/LocalExposure/localexposure.cs.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L51)                       | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_G                   |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L26)                                 | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_G                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L19)                            | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float4>`            |             ReflectionTransmittance            |                                        [ViewAtmosphere/Reflection.cs.hlsl:86](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Reflection.cs.hlsl#L86)                                        | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                   RimChanges                   |                                       [InteriorSun/PhysicalOpenings.hlsl:161](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L161)                                       | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |           SSPPNewbornVelocityLifetime          |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L22)                  | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<Source>`         |                    Selected                    |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L13)                           | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |               SettledDispatchArgs              |                   [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L27)                   | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                     SpdMip2                    |                                                      [Common/HiZ/SPD.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L32)                                                      | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |               SplatDrawArguments               |                           [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L10)                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |           TransparencyCompositionMask          |                                          [Upscaling/EncodeTexturesCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L16)                                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                    Velocity                    |                                                   [GrassWindSpringCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassWindSpringCS.hlsl#L11)                                                   | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                    Velocity                    |                                                    [TreeWindSpringCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWindSpringCS.hlsl#L14)                                                    | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                    Velocity                    |                                    [GrassCollision/CollisionUpdateCS.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L43)                                    | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                VelocityLifetime                |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L30)      | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                VelocityLifetime                |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L15)                | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                VelocityLifetime                |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L10)              | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture1D<uint>`             |                  WaterActivity                 |                              [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L5)                              | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture1D<uint>`             |                  WaterActivity                 |                              [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L8)                              | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                 WaveTileOutput                 |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L15)           | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                 lightIndexList                 |                                      [LightLimitFix/ClusterCullingCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L17)                                      | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture3D<uint>`             |               outAccumFramesArray              |                                          [Skylighting/UpdateProbesCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L26)                                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                    outDepth1                   |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L21)                                    | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                     outIlY                     |                                               [ScreenSpaceGI/blur.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L19)                                               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                     outIlY                     |                                          [ScreenSpaceGI/reproject.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L28)                                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                     outIlY                     |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L26)                                         | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<half4>`             |                     outIlY                     |                                           [ScreenSpaceGI/upsample.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L13)                                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float3>`            |                  outRadiance1                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L21)                                  | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                      outY                      |                                                 [ScreenSpaceGI/gi.cs.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L51)                                                 | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                  overflowCount                 |                                        [LightLimitFix/ShadowDemandCS.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L34)                                        | P+V+VR|                                                                                |
|   u10  |       |             `RWTexture2D<float>`             |                    SpdMip11                    |                                                      [Common/HiZ/SPD.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L42)                                                      | P+V+VR|                                                                                |
|   u11  |       |             `RWTexture2D<float>`             |                    SpdMip12                    |                                                      [Common/HiZ/SPD.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L43)                                                      | P+V+VR|                                                                                |
|   u12  |       |                   `Buffer`                   |                   SpdCounter                   |                                                      [Common/HiZ/SPD.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L44)                                                      | P+V+VR|                                                                                |
|   u2   |       |         `RWStructuredBuffer<float4>`         |                   Appearance                   |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L16)                | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                     Counts                     |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:165](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L165)                    | P+V+VR|                                                                                |
|   u2   |       |          `RWStructuredBuffer<uint2>`         |                    Deposits                    |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L25)                   | P+V+VR|                                                                                |
|   u2   |       |  `RWStructuredBuffer<SSPPParticleReference>` |               DynamicDestination               |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L11)              | P+V+VR|                                                                                |
|   u2   |       |    `RWStructuredBuffer<SSPPEmissionChunk>`   |                 EmissionChunks                 |             [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L9)             | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                  FreeArguments                 |                     [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L7)                     | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    LowMotion                   |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L23)                                  | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                  MainDepthCopy                 |                                           [TerrainBlending/DepthBlend.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainBlending/DepthBlend.hlsl#L5)                                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |               MotionVectorOutput               |                                          [Upscaling/EncodeTexturesCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L17)                                          | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                 MotionVectorsRW                |                                                 [DeferredCompositeCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DeferredCompositeCS.hlsl#L24)                                                 | P+V+VR|                                                                                |
|   u2   |       |           `RWStructuredBuffer<Job>`          |                     OutJobs                    |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L19)                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float4>`            |                   OutMaterial                  |                      [PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L17)                      | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float4>`            |                  OutputPreview                 |                                          [PhysicalSky/NdfGenerate.cs.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L50)                                          | P+V+VR|                                                                                |
|   u2   |       |              `RWTexture2D<uint>`             |                   OutputTiles                  |                                          [PhysicalBlood/WaterBloodCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L17)                                          | P+V+VR|                                                                                |
|   u2   |       | `RWStructuredBuffer<PhysicalBloodOwnedSplat>`|                   OwnedSplats                  |                              [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L9)                              | P+V+VR|                                                                                |
|   u2   |       |  `RWStructuredBuffer<SSPPParticleAuxState>`  |             ParticleAuxiliaryState             |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L8)                | P+V+VR|                                                                                |
|   u2   |       |  `RWStructuredBuffer<SSPPParticleReference>` |           PersistentDestinationArena           |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L31)      | P+V+VR|                                                                                |
|   u2   |       |  `RWStructuredBuffer<SSPPParticleReference>` |           PersistentDestinationArenaB          |              [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L10)              | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture3D<float>`             |                 PressureOutput2                |         [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L7)         | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture3D<float4>`            |               RWCloudAmbientView2              |                                           [PhysicalSky/CloudAmbient.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L22)                                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float4>`            |                    RWTexAux                    |                                         [PhysicalSky/Volumetrics.cs.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L385)                                         | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                    RWTexCoC                    |                                          [PostProcessing/DoF/dof.cs.hlsl:126](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L126)                                          | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_B                   |                           [PostProcessing/PhysicalGlare/threshold.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L16)                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_B                   |                                 [PostProcessing/PhysicalGlare/psf.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L27)                                 | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_B                 |                            [PostProcessing/PhysicalGlare/multiply.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L20)                            | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float4>`            |                   ReuseOutput                  |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L16)                               | P+V+VR|                                                                                |
|   u2   |       |         `RWStructuredBuffer<float4>`         |              SSPPNewbornAppearance             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L23)                  | P+V+VR|                                                                                |
|   u2   |       |          `RWStructuredBuffer<uint>`          |                    SortedIDs                   |    [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L14)    | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                     SpdMip3                    |                                                      [Common/HiZ/SPD.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L33)                                                      | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                     Terrain                    |               [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L53)               | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                 ToneDataOutput                 |                           [Upscaling/NeuralRendering/ColorTransferCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransferCS.hlsl#L18)                           | P+V+VR|                                                                                |
|   u2   |       |      `RWStructuredBuffer<SnowTerminal>`      |                    WaterSnow                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L16)                                 | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                  WaveDispatch                  |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L16)           | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                    WorkArgs                    |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L15)                                 | P+V+VR|                                                                                |
|   u2   |       |          `RWStructuredBuffer<uint>`          |                    demandMax                   |                                        [LightLimitFix/ShadowDemandCS.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L38)                                        | P+V+VR|                                                                                |
|   u2   |       |        `RWStructuredBuffer<LightGrid>`       |                    lightGrid                   |                                      [LightLimitFix/ClusterCullingCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L18)                                      | P+V+VR|                    [Unmatched](#hlsl-lightgrid-commonhlsli)                    |
|   u2   |       |             `RWTexture2D<float2>`            |                     outCoCg                    |                                                 [ScreenSpaceGI/gi.cs.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L52)                                                 | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                    outDepth2                   |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L22)                                    | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    outIlCoCg                   |                                               [ScreenSpaceGI/blur.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/blur.cs.hlsl#L20)                                               | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    outIlCoCg                   |                                          [ScreenSpaceGI/reproject.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/reproject.cs.hlsl#L29)                                          | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    outIlCoCg                   |                                         [ScreenSpaceGI/stereoSync.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/stereoSync.cs.hlsl#L27)                                         | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<half2>`             |                    outIlCoCg                   |                                           [ScreenSpaceGI/upsample.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L14)                                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float3>`            |                  outRadiance2                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L22)                                  | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                  outRemappedAo                 |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L31)                                     | P+V+VR|                                                                                |
|   u2   |       |              `RWTexture3D<uint>`             |                outShadowBitmask                |                                          [Skylighting/UpdateProbesCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L28)                                          | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                    Arguments                   |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L20)                           | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float2>`            |               ChainedMotionOutput              |                               [Upscaling/NeuralRendering/GainReuseCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L17)                               | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                   DepthOutput                  |                                          [Upscaling/EncodeTexturesCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L19)                                          | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                  ExpandedProxy                 |                                  [Upscaling/NeuralRendering/LowResCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L24)                                  | P+V+VR|                                                                                |
|   u3   |       |  `RWStructuredBuffer<CaptureLightingState>`  |                  LightingState                 |                                      [DynamicCubemaps/CaptureCommon.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L25)                                      | P+V+VR|           [Unmatched](#hlsl-capturelightingstate-capturecommonhlsli)           |
|   u3   |       |          `RWStructuredBuffer<uint4>`         |                    Metadata                    |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L17)                | P+V+VR|                                                                                |
|   u3   |       |          `RWStructuredBuffer<uint4>`         |                    Metadata                    |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L13)              | P+V+VR|                                                                                |
|   u3   |       |  `RWStructuredBuffer<SSPPParticleAuxState>`  |             ParticleAuxiliaryState             |              [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L11)              | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture3D<float>`             |                 PressureOutput3                |         [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L8)         | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture3D<float4>`            |               RWCloudAmbientView3              |                                           [PhysicalSky/CloudAmbient.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L23)                                           | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float2>`            |                 RWLightningMask                |                                         [PhysicalSky/Volumetrics.cs.hlsl:181](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L181)                                         | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                  RWTexCoCTile                  |                                          [PostProcessing/DoF/dof.cs.hlsl:127](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L127)                                          | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                 RWTexFilteredTr                |                                               [PhysicalSky/CloudBlur.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L9)                                               | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                 RasterArguments                |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L24)                           | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                 RibbonArguments                |                     [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L8)                     | P+V+VR|                                                                                |
|   u3   |       |          `RWStructuredBuffer<uint4>`         |               SSPPNewbornMetadata              |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L24)                  | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                     SpdMip4                    |                                                      [Common/HiZ/SPD.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L34)                                                      | P+V+VR|                                                                                |
|   u3   |       |          `RWStructuredBuffer<uint>`          |                   SplatState                   |                             [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L10)                             | P+V+VR|                                                                                |
|   u3   |       |              `RWTexture2D<uint>`             |                   WashedBlood                  |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L21)                   | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                    WaterArgs                   |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L17)                                 | P+V+VR|                                                                                |
|   u3   |       |          `RWStructuredBuffer<uint>`          |                  WaveWorkTiles                 |           [PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L17)           | P+V+VR|                                                                                |
|   u3   |       |  `RWStructuredBuffer<SSPPParticleAuxState>`  |         WritableParticleAuxiliaryState         |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L32)      | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                    outDepth3                   |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L23)                                    | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                  outGISpecular                 |                                                 [ScreenSpaceGI/gi.cs.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L53)                                                 | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<half4>`             |                  outGiSpecular                 |                                           [ScreenSpaceGI/upsample.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/upsample.cs.hlsl#L15)                                           | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float3>`            |                  outRadiance3                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L23)                                  | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                 outRemappedIlY                 |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L33)                                     | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture3D<float>`             |               outShadowVisibility              |                                          [Skylighting/UpdateProbesCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L29)                                          | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture2D<uint>`             |              CoherentWaterSources              |                              [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L6)                              | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture2D<uint>`             |              CoherentWaterSources              |                             [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L11)                             | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                   ContactData                  |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L33)      | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                   ContactData                  |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L18)                | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                   ContactData                  |              [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L14)              | P+V+VR|                                                                                |
|   u4   |       |  `RWStructuredBuffer<SSPPParticleReference>` |                 InputRouteArena                |              [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L12)              | P+V+VR|                                                                                |
|   u4   |       |          `RWStructuredBuffer<uint>`          |                  LastProduced                  |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:329](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L329)                    | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |               LightningCandidates              |                                          [PhysicalSky/LightningView.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L10)                                          | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<Bundle>`         |                   OutBundles                   |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L18)                           | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float2>`         |               OutPupilCoordinates              |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L38)                           | P+V+VR|                                                                                |
|   u4   |       |          `RWStructuredBuffer<uint>`          |                  PlanRequests                  |                         [PostProcessing/PhysicalLensFlare/planning.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L6)                         | P+V+VR|                                                                                |
|   u4   |       |  `RWStructuredBuffer<CloudReflectionLayer>`  |             RWCloudReflectionLower             |                                        [PhysicalSky/CloudReflection.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudReflection.hlsli#L22)                                        | P+V+VR|          [Unmatched](#hlsl-cloudreflectionlayer-cloudreflectionhlsli)          |
|   u4   |       |             `RWTexture2D<float4>`            |               RWLightningChannels              |                                          [PhysicalSky/LightningView.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L13)                                          | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float4>`            |                RWTexFilteredLum                |                                              [PhysicalSky/CloudBlur.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L10)                                              | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture2D<uint>`             |                  RWUpperTiles                  |                                         [PhysicalSky/UpperCloudTiles.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/UpperCloudTiles.hlsli#L5)                                         | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                   RegionData                   |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L16)                           | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |             SSPPNewbornContactData             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L25)                  | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                     SpdMip5                    |                                                      [Common/HiZ/SPD.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L35)                                                      | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float3>`            |                   SpecularRW                   |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L35)                                 | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture3D<float4>`            |                 VelocityOutput0                |         [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L9)         | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture1D<uint>`             |                  WaterActivity                 |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L22)                   | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture3D<uint>`             |                   outCoverage                  |                                          [Skylighting/UpdateProbesCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L31)                                          | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                    outDepth4                   |                                    [ScreenSpaceGI/prefilterDepths.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterDepths.cs.hlsl#L24)                                    | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<half3>`             |                   outPrevGeo                   |                                                 [ScreenSpaceGI/gi.cs.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/gi.cs.hlsl#L54)                                                 | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float3>`            |                  outRadiance4                  |                                  [ScreenSpaceGI/prefilterRadiance.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L24)                                  | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float2>`            |                outRemappedIlCoCg               |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L34)                                     | P+V+VR|                                                                                |
|   u5   |       |  `RWStructuredBuffer<SSPPParticleReference>` |              MaintenanceRouteArena             |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L34)      | P+V+VR|                                                                                |
|   u5   |       |          `RWStructuredBuffer<uint>`          |                 OutRasterQuads                 |                           [PostProcessing/PhysicalLensFlare/flare.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L23)                           | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float2>`            |                  OutputBounds                  |                                        [PhysicalSky/MidCloudBounds.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudBounds.cs.hlsl#L3)                                        | P+V+VR|                                                                                |
|   u5   |       |  `RWStructuredBuffer<SSPPParticleReference>` |                OutputRouteArena                |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L19)                | P+V+VR|                                                                                |
|   u5   |       |         `RWStructuredBuffer<float4>`         |                   PlanOutput                   |                         [PostProcessing/PhysicalLensFlare/planning.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L3)                         | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float2>`            |              RWCloudWeatherBounds              |                                             [PhysicalSky/CloudBounds.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBounds.hlsli#L6)                                             | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float4>`            |                RWLightningColor                |                                          [PhysicalSky/LightningView.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L14)                                          | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float4>`            |                RWTexFilteredAux                |                                              [PhysicalSky/CloudBlur.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBlur.hlsli#L11)                                              | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float3>`            |                  ReflectanceRW                 |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L36)                                 | P+V+VR|                                                                                |
|   u5   |       |  `RWStructuredBuffer<SSPPParticleReference>` |              SSPPNewbornRouteArena             |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L26)                  | P+V+VR|                                                                                |
|   u5   |       |  `RWStructuredBuffer<SSPPParticleReference>` |                 SSPPRouteArena                 |                   [ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli#L7)                   | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float>`             |                     SpdMip6                    |                                                      [Common/HiZ/SPD.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L36)                                                      | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture3D<float4>`            |                 VelocityOutput1                |        [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L10)        | P+V+VR|                                                                                |
|   u5   |       |              `RWTexture2D<uint>`             |                   WaterTiles                   |                              [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L7)                              | P+V+VR|                                                                                |
|   u5   |       |              `RWTexture2D<uint>`             |                   WaterTiles                   |                             [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L12)                             | P+V+VR|                                                                                |
|   u5   |       |              `RWTexture2D<uint>`             |                   WaterTiles                   |                   [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L23)                   | P+V+VR|                                                                                |
|   u5   |       |         `RWStructuredBuffer<float4>`         |                   WaveKernel                   |                   [PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl:79](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl#L79)                   | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float4>`            |            outRemappedPrevGISpecular           |                                     [ScreenSpaceGI/radianceDisocc.cs.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/radianceDisocc.cs.hlsl#L35)                                     | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float3>`            |                     MasksRW                    |                                 [VRStereoOptimizations/GBufferFillCS.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/GBufferFillCS.hlsl#L37)                                 | P+V+VR|                                                                                |
|   u6   |       |  `RWStructuredBuffer<SSPPParticleAuxState>`  |             ParticleAuxiliaryState             |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L20)                | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float2>`            |               RWCloudHeightBounds              |                                             [PhysicalSky/CloudBounds.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBounds.hlsli#L4)                                             | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float4>`            |               RWCloudHeightTiles               |                                             [PhysicalSky/CloudBounds.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBounds.hlsli#L5)                                             | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float4>`            |                  RWStormMotion                 |                                         [PhysicalSky/Volumetrics.cs.hlsl:213](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L213)                                         | P+V+VR|                                                                                |
|   u6   |       |  `RWStructuredBuffer<SSPPParticleExitEvent>` |                 SSPPEventArena                 |                   [ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli#L8)                   | P+V+VR|                                                                                |
|   u6   |       |  `RWStructuredBuffer<SSPPParticleAuxState>`  |            SSPPNewbornAuxiliaryState           |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L27)                  | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float>`             |                     SpdMip7                    |                                                      [Common/HiZ/SPD.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L38)                                                      | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture3D<float4>`            |                 VelocityOutput2                |        [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L11)        | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                             [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L13)                             | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                                 [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L18)                                 | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                    [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:168](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L168)                    | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                     [ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleArgsCS.hlsl#L9)                     | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |      [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L35)      | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                 [ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleClassifyCS.hlsl#L8)                 | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L21)                | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |            [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L10)            | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |           [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommandCS.hlsl#L5)           | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |            [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L8)            | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |            [ScreenSpacePhysicalParticles/Core/ParticleEventConsumerCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEventConsumerCS.hlsl#L4)            | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                [ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleFreeMergeCS.hlsl#L9)                | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                  [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L28)                  | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |            [ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbonPrepareCS.hlsl#L7)            | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |                   [ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRouting.hlsli#L9)                   | P+V+VR|                                                                                |
|   u7   |       |          `RWStructuredBuffer<uint>`          |                    Counters                    |              [ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleTransitionCS.hlsl#L13)              | P+V+VR|                                                                                |
|   u7   |       |              `RWTexture2D<uint>`             |                  RWStormTiles                  |                                           [PhysicalSky/CloudDispatch.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudDispatch.hlsli#L7)                                           | P+V+VR|                                                                                |
|   u7   |       |             `RWTexture2D<float>`             |                     SpdMip8                    |                                                      [Common/HiZ/SPD.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L39)                                                      | P+V+VR|                                                                                |
|   u7   |       |             `RWTexture3D<float4>`            |                 VelocityOutput3                |        [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L12)        | P+V+VR|                                                                                |
|   u8   |       |             `RWTexture2D<float>`             |                     SpdMip9                    |                                                      [Common/HiZ/SPD.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L40)                                                      | P+V+VR|                                                                                |
|   u9   |       |             `RWTexture2D<float>`             |                    SpdMip10                    |                                                      [Common/HiZ/SPD.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L41)                                                      | P+V+VR|                                                                                |

# Struct Comparison Results

***

## HLSL `PerGeometry` (BloodSplatter.hlsl)

**HLSL File:** [BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/BloodSplatter.hlsl#L63)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (DistantTree.hlsl)

**HLSL File:** [DistantTree.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L187)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (DistantTree.hlsl)

**HLSL File:** [DistantTree.hlsl:65](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L65)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (DistantTree.hlsl)

**HLSL File:** [DistantTree.hlsl:174](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L174)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (DistantTree.hlsl)

**HLSL File:** [DistantTree.hlsl:180](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DistantTree.hlsl#L180)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:113](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L113)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerTechnique` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:487](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L487)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:494](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L494)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:501](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L501)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 22
*   Status: Unmatched

***

## HLSL `IndexedTexcoordBuffer` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L171)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Effect.hlsl)

**HLSL File:** [Effect.hlsl:481](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effect.hlsl#L481)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISAlphaBlend.hlsl)

**HLSL File:** [ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISAlphaBlend.hlsl#L45)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISApplyReflections.hlsl)

**HLSL File:** [ISApplyReflections.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyReflections.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISApplyVolumetricLighting.hlsl)

**HLSL File:** [ISApplyVolumetricLighting.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISApplyVolumetricLighting.hlsl#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISBlur.hlsl)

**HLSL File:** [ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISBlur.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISCompositeLensFlareVolumetricLighting.hlsl)

**HLSL File:** [ISCompositeLensFlareVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCompositeLensFlareVolumetricLighting.hlsl#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISCopy.hlsl)

**HLSL File:** [ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISCopy.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDepthOfField.hlsl)

**HLSL File:** [ISDepthOfField.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDepthOfField.hlsl#L46)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDoubleVision.hlsl)

**HLSL File:** [ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDoubleVision.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDownsample.hlsl)

**HLSL File:** [ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISDownsample.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISExp.hlsl)

**HLSL File:** [ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISExp.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISFullScreenVR.hlsl)

**HLSL File:** [ISFullScreenVR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISFullScreenVR.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISHDR.hlsl)

**HLSL File:** [ISHDR.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISHDR.hlsl#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISIBLensFlare.hlsl)

**HLSL File:** [ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISIBLensFlare.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISLightingComposite.hlsl)

**HLSL File:** [ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLightingComposite.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISLocalMap.hlsl)

**HLSL File:** [ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISLocalMap.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISMap.hlsl)

**HLSL File:** [ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISMap.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISNoise.hlsl)

**HLSL File:** [ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISNoise.hlsl#L43)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISRadialBlur.hlsl)

**HLSL File:** [ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRadialBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISReflectionsRayTracing.hlsl)

**HLSL File:** [ISReflectionsRayTracing.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISReflectionsRayTracing.hlsl#L36)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISRefraction.hlsl)

**HLSL File:** [ISRefraction.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISRefraction.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOBlur.hlsl)

**HLSL File:** [ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOCameraZ.hlsl)

**HLSL File:** [ISSAOCameraZ.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOCameraZ.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOComposite.hlsl)

**HLSL File:** [ISSAOComposite.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOComposite.hlsl#L32)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOMinify.hlsl)

**HLSL File:** [ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSAOMinify.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSimpleColor.hlsl)

**HLSL File:** [ISSimpleColor.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISSimpleColor.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISTemporalAA.hlsl)

**HLSL File:** [ISTemporalAA.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L32)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISUpsampleDynamicResolution.hlsl)

**HLSL File:** [ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISUpsampleDynamicResolution.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISVolumetricLighting.hlsl)

**HLSL File:** [ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLighting.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerTechnique` (ISVolumetricLightingAccumulateCS.hlsl)

**HLSL File:** [ISVolumetricLightingAccumulateCS.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingAccumulateCS.hlsl#L36)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `CBSize` (ISVolumetricLightingBlurHCS.hlsl)

**HLSL File:** [ISVolumetricLightingBlurHCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VLData` (ISVolumetricLightingBlurHCS.hlsl)

**HLSL File:** [ISVolumetricLightingBlurHCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurHCS.hlsl#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CBSize` (ISVolumetricLightingBlurVCS.hlsl)

**HLSL File:** [ISVolumetricLightingBlurVCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VLData` (ISVolumetricLightingBlurVCS.hlsl)

**HLSL File:** [ISVolumetricLightingBlurVCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingBlurVCS.hlsl#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerTechnique` (ISVolumetricLightingRaymarchCS.hlsl)

**HLSL File:** [ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISVolumetricLightingRaymarchCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterBlend.hlsl)

**HLSL File:** [ISWaterBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterBlend.hlsl#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterDisplacement.hlsl)

**HLSL File:** [ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterDisplacement.hlsl#L71)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterFlow.hlsl)

**HLSL File:** [ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWaterFlow.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWorldMap.hlsl)

**HLSL File:** [ISWorldMap.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISWorldMap.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (LensFlare.hlsl)

**HLSL File:** [LensFlare.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LensFlare.hlsl#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:878](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L878)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:885](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L885)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 24
*   Status: Unmatched

***

## HLSL `PerGeometry` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:943](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L943)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:231](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L231)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `AlphaTestRefBuffer` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:985](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L985)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `RainDrawData` (Particle.hlsl)

**HLSL File:** [Particle.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerTechnique` (Particle.hlsl)

**HLSL File:** [Particle.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L111)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (Particle.hlsl)

**HLSL File:** [Particle.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L390)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L111)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `GrassBucket` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:205](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L205)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `GrassOptimizationsEyeCB` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L216)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `cb7` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:225](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L225)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `cb8` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:230](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L230)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:622](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L622)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:630](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L630)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerMaterial` (RunGrass.hlsl)

**HLSL File:** [RunGrass.hlsl:703](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RunGrass.hlsl#L703)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (Sky.hlsl)

**HLSL File:** [Sky.hlsl:334](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L334)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Sky.hlsl)

**HLSL File:** [Sky.hlsl:340](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Sky.hlsl#L340)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerPass` (UnderwaterFogToDepthOfField.hlsl)

**HLSL File:** [UnderwaterFogToDepthOfField.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/UnderwaterFogToDepthOfField.hlsl#L32)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerTechnique` (Utility.hlsl)

**HLSL File:** [Utility.hlsl:440](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L440)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerMaterial` (Utility.hlsl)

**HLSL File:** [Utility.hlsl:449](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L449)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (Utility.hlsl)

**HLSL File:** [Utility.hlsl:132](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L132)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Utility.hlsl)

**HLSL File:** [Utility.hlsl:487](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Utility.hlsl#L487)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Water.hlsl)

**HLSL File:** [Water.hlsl:398](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L398)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerMaterial` (Water.hlsl)

**HLSL File:** [Water.hlsl:415](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L415)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PerGeometry` (Water.hlsl)

**HLSL File:** [Water.hlsl:433](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L433)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `LLPerGeometry` (Color.hlsli)

**HLSL File:** [Common/Color.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Color.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CSUtilityPerGeometry` (Color.hlsli)

**HLSL File:** [Common/Color.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Color.hlsli#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerFrame` (FrameBuffer.hlsli)

**HLSL File:** [Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/FrameBuffer.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `PerShader` (Permutation.hlsli)

**HLSL File:** [Common/Permutation.hlsli:123](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Permutation.hlsli#L123)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 33
*   Status: Unmatched

***

## HLSL `SharedData` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 46
*   Status: Unmatched

## Composite Buffer: FeatureData

### HLSL `GrassLightingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:70](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L70)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

### HLSL `CPMSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:91](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L91)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

### HLSL `CubemapCreatorSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:102](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L102)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `TerraOccSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:110](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L110)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

### HLSL `LightLimitFixSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L120)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

### HLSL `WetnessEffectsSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L140)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 56
*   Status: Unmatched

### HLSL `SkylightingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:214](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L214)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 18
*   Status: Unmatched

### HLSL `CloudShadowsSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:243](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L243)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `CloudRelightSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:249](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L249)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

### HLSL `ProceduralSunSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:260](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L260)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

### HLSL `LODBlendingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:277](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L277)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `HairSpecularSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:289](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L289)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

### HLSL `TerrainVariationSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:312](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L312)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `IBLSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:318](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L318)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

### HLSL `ExtendedTranslucencySettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L338)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

### HLSL `CSUtilitySettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:346](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L346)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 61
*   Status: Unmatched

### HLSL `WindSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:411](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L411)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `LinearLightingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:418](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L418)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

### HLSL `ENBSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:434](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L434)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 104
*   Status: Unmatched

### HLSL `TerrainBlendingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:575](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L575)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `ExponentialHeightFogSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:601](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L601)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 54
*   Status: Unmatched

### HLSL `TruePBRSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:662](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L662)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

### HLSL `FoliageLightingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:670](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L670)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

### HLSL `SkinData` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:680](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L680)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `VanillaFresnelSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:691](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L691)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

### HLSL `BloomSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:707](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L707)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

### HLSL `PostProcessingSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:721](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L721)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `GrassCollisionData` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:727](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L727)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

### HLSL `ExtendedHorizonSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:738](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L738)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `PhysSkyData` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:744](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L744)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 65
*   Status: Unmatched

### HLSL `RealRainSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:830](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L830)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

### HLSL `ViewAtmosphereSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:581](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L581)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

### HLSL `ProceduralAuroraSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:924](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L924)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

### HLSL `AtmosphericOpticsSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:946](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L946)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PreviousBonesBuffer` (Skinned.hlsli)

**HLSL File:** [Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Skinned.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `BonesBuffer` (Skinned.hlsli)

**HLSL File:** [Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Skinned.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `VRValues` (VR.hlsli)

**HLSL File:** [Common/VR.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/VR.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `HiZParams` (GrassHiZCS.hlsl)

**HLSL File:** [Common/HiZ/GrassHiZCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/GrassHiZCS.hlsl#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SpdParams` (SPD.hlsl)

**HLSL File:** [Common/HiZ/SPD.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/HiZ/SPD.hlsl#L50)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BC6HEncodeCB` (BC6HEncodeCS.hlsl)

**HLSL File:** [DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `UpdateData` (CaptureCommon.hlsli)

**HLSL File:** [DynamicCubemaps/CaptureCommon.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SpecularMapFilterSettings` (SpecularIrradianceCS.hlsl)

**HLSL File:** [DynamicCubemaps/SpecularIrradianceCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/SpecularIrradianceCS.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `SunMaskParams` (AdaptationSunMaskPS.hlsl)

**HLSL File:** [Effects11/AdaptationSunMaskPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/AdaptationSunMaskPS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `ColorCorrectionParams` (ColorCorrectionCS.hlsl)

**HLSL File:** [Effects11/ColorCorrectionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ColorCorrectionCS.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DitherParams` (CopyPS.hlsl)

**HLSL File:** [Effects11/CopyPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/CopyPS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `EyeCropParams` (EyeCropCopyDepthPS.hlsl)

**HLSL File:** [Effects11/EyeCropCopyDepthPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyDepthPS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `EyeCropParams` (EyeCropCopyPS.hlsl)

**HLSL File:** [Effects11/EyeCropCopyPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/EyeCropCopyPS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `SunRaysData` (SunRaysPS.hlsl)

**HLSL File:** [Effects11/SunRaysPS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/SunRaysPS.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `VLData` (VolumetricRaysCommon.hlsli)

**HLSL File:** [Effects11/VolumetricRaysCommon.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/VolumetricRaysCommon.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VolumetricFogCB` (VolumetricFogCSCommon.hlsli)

**HLSL File:** [ExponentialHeightFog/VolumetricFogCSCommon.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExponentialHeightFog/VolumetricFogCSCommon.hlsli#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `BuildCB` (HeightPyramid.cs.hlsl)

**HLSL File:** [ExtendedMaterials/HeightPyramid.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/HeightPyramid.cs.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrameCB` (CollisionUpdateCS.hlsl)

**HLSL File:** [GrassCollision/CollisionUpdateCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `CullParams` (GrassCullingCS.hlsl)

**HLSL File:** [GrassOptimizations/GrassCullingCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

***

## HLSL `DispatchParams` (GrassCullingCS.hlsl)

**HLSL File:** [GrassOptimizations/GrassCullingCS.hlsl:107](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L107)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrame` (HDROutputCS.hlsl)

**HLSL File:** [HDRDisplay/HDROutputCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/HDROutputCS.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `PerFrame` (UIBrightnessCS.hlsl)

**HLSL File:** [HDRDisplay/UIBrightnessCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/HDRDisplay/UIBrightnessCS.hlsl#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `Shape` (OpeningShell.hlsl)

**HLSL File:** [InteriorSun/OpeningShell.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/OpeningShell.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Openings` (PhysicalOpenings.hlsl)

**HLSL File:** [InteriorSun/PhysicalOpenings.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `Pane` (WindowShadow.hlsl)

**HLSL File:** [InteriorSun/WindowShadow.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/WindowShadow.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerFrame` (ClusterBuildingCS.hlsl)

**HLSL File:** [LightLimitFix/ClusterBuildingCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterBuildingCS.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrame` (ClusterCullingCS.hlsl)

**HLSL File:** [LightLimitFix/ClusterCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ClusterCullingCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerFrame` (ShadowDemandCS.hlsl)

**HLSL File:** [LightLimitFix/ShadowDemandCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDemandCS.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CopyParams` (ShadowDepthCopy.hlsl)

**HLSL File:** [LightLimitFix/ShadowDepthCopy.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthCopy.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (ShadowDepthPyramidCS.hlsl)

**HLSL File:** [LightLimitFix/ShadowDepthPyramidCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthPyramidCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `WarpParams` (ShadowDepthWarp.hlsl)

**HLSL File:** [LightLimitFix/ShadowDepthWarp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/ShadowDepthWarp.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CasterData` (Caster.hlsl)

**HLSL File:** [LODShadows/Caster.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `MaskData` (FilterMask.cs.hlsl)

**HLSL File:** [LODShadows/FilterMask.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/FilterMask.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

## Composite Buffer: EffectMapData

### HLSL `MapData` (LODShadows.hlsli)

**HLSL File:** [LODShadows/LODShadows.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L34)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `BoundsData` (RayBounds.cs.hlsl)

**HLSL File:** [LODShadows/RayBounds.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/RayBounds.cs.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BlurBuffer` (BackgroundBlur.hlsli)

**HLSL File:** [Menu/BackgroundBlur.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlur.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `OwnedSplats` (PhysicalBloodShared.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodShared.hlsl:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L94)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `PhysicalBloodSharedRender` (PhysicalBloodShared.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodShared.hlsl:104](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L104)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `OwnedSplats` (PhysicalBloodSplatStorageCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `PhysicalBloodSharedRender` (PhysicalBloodSplatStorageCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodSplatStorageCS.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `PhysicalBloodWaterDeath` (PhysicalBloodWaterDeathCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterDeathCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `OwnedSplats` (PhysicalBloodWaterEventCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `PhysicalBloodTerminalEvent` (PhysicalBloodWaterEventCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodWaterEventCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWaterEventCS.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PhysicalBloodWaterField` (WaterBlood.hlsli)

**HLSL File:** [PhysicalBlood/WaterBlood.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBlood.hlsli#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `WaterField` (WaterBloodCS.hlsl)

**HLSL File:** [PhysicalBlood/WaterBloodCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/WaterBloodCS.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `PhysicalLeavesCanopyNewborn` (PhysicalLeavesCanopyNewbornCS.hlsl)

**HLSL File:** [PhysicalLeaves/PhysicalLeavesCanopyNewbornCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesCanopyNewbornCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `RenderSettings` (PhysicalLeavesShared.hlsl)

**HLSL File:** [PhysicalLeaves/PhysicalLeavesShared.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

## Composite Buffer: CB

### HLSL `NoiseLayer` (CirrusGenerate.cs.hlsl)

**HLSL File:** [PhysicalSky/CirrusGenerate.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CirrusGenerate.cs.hlsl#L5)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CloudAmbientVolumeConstants` (CloudAmbient.hlsli)

**HLSL File:** [PhysicalSky/CloudAmbient.hlsli:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L31)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CloudBoundaryParameters` (CloudBoundary.hlsl)

**HLSL File:** [PhysicalSky/CloudBoundary.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `CrossSectionCB` (CloudCrossSection.cs.hlsl)

**HLSL File:** [PhysicalSky/CloudCrossSection.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudCrossSection.cs.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VoxelLightingUpdate` (CloudVoxel.hlsli)

**HLSL File:** [PhysicalSky/CloudVoxel.hlsli:238](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudVoxel.hlsli#L238)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DiskPhaseConstants` (DiskPhaseLut.cs.hlsl)

**HLSL File:** [PhysicalSky/DiskPhaseLut.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/DiskPhaseLut.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `LocalNdfParameters` (LocalNdf.cs.hlsl)

**HLSL File:** [PhysicalSky/LocalNdf.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LocalNdf.cs.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

## Composite Buffer: Parameters

### HLSL `NoiseLayer` (MidCloudGenerate.cs.hlsl)

**HLSL File:** [PhysicalSky/MidCloudGenerate.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloudGenerate.cs.hlsl#L3)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

## Composite Buffer: CB

### HLSL `NoiseLayer` (NdfGenerate.cs.hlsl)

**HLSL File:** [PhysicalSky/NdfGenerate.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/NdfGenerate.cs.hlsl#L5)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

## Composite Buffer: VolumetricCloudConstants

### HLSL `VolumetricCloudData` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L59)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 67
*   Status: Unmatched

***

## HLSL `CloudStorms` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:241](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L241)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `Survey` (ElevatedSurvey.hlsl)

**HLSL File:** [PhysicalSnow/ElevatedSurvey.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PhysicalSnowRender` (PhysicalSnowShared.hlsl)

**HLSL File:** [PhysicalSnow/PhysicalSnowShared.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

***

## HLSL `SnowTerminalFrame` (PhysicalSnowTerminalCS.hlsl)

**HLSL File:** [PhysicalSnow/PhysicalSnowTerminalCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowTerminalCS.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `RedistributionParams` (SnowRedistribution.hlsl)

**HLSL File:** [PhysicalSnow/SnowRedistribution.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `TransportData` (SnowTransport.hlsli)

**HLSL File:** [PhysicalSnow/SnowTransport.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowTransport.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CopyConstants` (copy.ps.hlsl)

**HLSL File:** [PostProcessing/copy.ps.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/copy.ps.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `BorderCB` (border.cs.hlsl)

**HLSL File:** [PostProcessing/Border/border.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border.cs.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BorderCB` (border\_clear\_mv.cs.hlsl)

**HLSL File:** [PostProcessing/Border/border\_clear\_mv.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Border/border_clear_mv.cs.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CameraCB` (camera.hlsli)

**HLSL File:** [PostProcessing/Camera/camera.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Camera/camera.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `BloomCB` (bloom.ps.hlsl)

**HLSL File:** [PostProcessing/CODBloom/bloom.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/CODBloom/bloom.ps.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CopyConstants` (composite.ps.hlsl)

**HLSL File:** [PostProcessing/Composite/composite.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `LocalExposureCB` (composite.ps.hlsl)

**HLSL File:** [PostProcessing/Composite/composite.ps.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L60)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `AutoExposureCB` (composite.ps.hlsl)

**HLSL File:** [PostProcessing/Composite/composite.ps.hlsl:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L120)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `CompositeCB` (composite.ps.hlsl)

**HLSL File:** [PostProcessing/Composite/composite.ps.hlsl:203](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Composite/composite.ps.hlsl#L203)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `DoFCB` (dof.cs.hlsl)

**HLSL File:** [PostProcessing/DoF/dof.cs.hlsl:155](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L155)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 30
*   Status: Unmatched

***

## HLSL `AutoExposureCB` (common.hlsli)

**HLSL File:** [PostProcessing/HistogramAutoExposure/common.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/HistogramAutoExposure/common.hlsli#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `LensFlareConstants` (lensflare.cs.hlsl)

**HLSL File:** [PostProcessing/LensFlare/lensflare.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare.cs.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `LensFlareConstants` (lensflare\_fft.cs.hlsl)

**HLSL File:** [PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L41)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `LocalExposureCB` (localexposure.cs.hlsl)

**HLSL File:** [PostProcessing/LocalExposure/localexposure.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/LocalExposure/localexposure.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 18
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_blurpass.cs.hlsl)

**HLSL File:** [PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_horizontalpass.cs.hlsl)

**HLSL File:** [PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_neighborpass.cs.hlsl)

**HLSL File:** [PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_verticalpass.cs.hlsl)

**HLSL File:** [PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `GlareCB` (aperture.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/aperture.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 47
*   Status: Unmatched

***

## HLSL `GlareCB` (composite.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/composite.cs.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/composite.cs.hlsl#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 47
*   Status: Unmatched

***

## HLSL `GlareCB` (fft.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/fft.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/fft.cs.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `GlareCB` (multiply.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/multiply.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `GlareCB` (psf.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/psf.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/psf.cs.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 29
*   Status: Unmatched

***

## HLSL `GlareCB` (tearfilm.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

***

## HLSL `GlareCB` (threshold.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalGlare/threshold.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 47
*   Status: Unmatched

***

## HLSL `GhostChannel` (beam.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/beam.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `ExposureParameters` (exposure.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/exposure.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/exposure.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `GhostChannel` (ghost.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/ghost.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GhostWaveParameters` (ghost\_wave.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

## Composite Buffer: LensParameters

### HLSL `Interface` (optics.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/optics.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L5)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `ImageParameters` (diffraction\_image.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `FocusParameters` (focus.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/focus.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `ImageParameters` (image.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

## Composite Buffer: ImagingParameters

### HLSL `Surface` (trace.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L4)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `CameraTableParameters` (trace.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L187)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VignetteCB` (vignette.ps.hlsl)

**HLSL File:** [PostProcessing/Vignette/vignette.ps.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/Vignette/vignette.ps.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (Curtains.hlsl)

**HLSL File:** [RealRain/Curtains.hlsl:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Curtains.hlsl#L78)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (Layers.hlsl)

**HLSL File:** [RealRain/Layers.hlsl:183](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/Layers.hlsl#L183)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `OcclusionCameraCB` (OccluderBoxVS.hlsl)

**HLSL File:** [ReverseZ/OccluderBoxVS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderBoxVS.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (OccluderDepthDownscalePS.hlsl)

**HLSL File:** [ReverseZ/OccluderDepthDownscalePS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderDepthDownscalePS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SSGICB` (common.hlsli)

**HLSL File:** [ScreenSpaceGI/common.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceGI/common.hlsli#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `Capture` (OrthographicHeightCapture.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `Debug` (OrthographicHeightDebugCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightDebugCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `HeightUpdateConstants` (OrthographicHeightUpdate.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PointLightParams` (ParticlePointLightCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/ParticlePointLightCS.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `Capture` (RadialDepthCapture.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/RadialDepthCapture.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/RadialDepthCapture.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `Debug` (RadialDepthDebugCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/RadialDepthDebugCS.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `CoatingParameters` (ActorCoatings.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorCoatings.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CoatingCoordinates` (ActorGeneratedUV.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `Paint` (ActorLookup.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CoatingParameters` (ActorLookup.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SSPPFrameConstants` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:294](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L294)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 22
*   Status: Unmatched

***

## HLSL `SSPPLifecycleFrameConstants` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L327)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 16
*   Status: Unmatched

***

## HLSL `SSPPRenderFrameConstants` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:360](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L360)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FrameRequests` (ParticleEmissionCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `EmissionChunks` (ParticleEmissionCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `ParticleTemplates` (ParticleEmissionCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionCS.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `FrameRequests` (ParticleEmissionPlanCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `ParticleTemplates` (ParticleEmissionPlanCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `Features` (ParticleEmissionPlanCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `EmissionChunks` (ParticleEmissionPlanCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmissionPlanCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SSPPEmitterFrameConstants` (ParticleEmitterCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L94)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 18
*   Status: Unmatched

***

## HLSL `ActiveEmitterHandles` (ParticleEmitterUpdateCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `EmissionProfiles` (ParticleEmitterUpdateCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `FrameRequests` (ParticleEmitterUpdateCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterUpdateCS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `SSPPNewbornRequests` (ParticleNewborn.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `SSPPNewbornChunks` (ParticleNewborn.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SSPPNewbornTemplates` (ParticleNewborn.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleNewborn.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `RestingInputs` (ParticleResting.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleResting.hlsli#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `SSPPRibbonConstants` (ParticleRibbon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleRibbon.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleRibbon.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CollisionRules` (ParticleCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `SSPPCollisionFrame` (ParticleCollisionFrame.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollisionFrame.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollisionFrame.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `BoundaryConstants` (DepthBoundaryCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/DepthBoundaryCS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `VoxelDebug` (VoxelDebug.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `LocalPressureConstants` (WindFieldLocalPressureCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SSPPForceMapping` (WindFieldSampling.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSampling.hlsli#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SolverConstants` (WindFieldSolver.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/WindFieldSolver.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldSolver.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `NativeBins` (NativeParticleBinCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleBinCS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `NativeImport` (NativeParticleNewbornCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `NativeMaterial` (NativeParticleRender.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 21
*   Status: Unmatched

***

## HLSL `NativeFrame` (NativeParticleRender.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L39)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

## Composite Buffer: LocalContactCB

### HLSL `ContactLight` (LocalContactCS.hlsl)

**HLSL File:** [ScreenSpaceShadows/LocalContactCS.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/LocalContactCS.hlsl#L35)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerFrame` (RaymarchCS.hlsl)

**HLSL File:** [ScreenSpaceShadows/RaymarchCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/RaymarchCS.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

***

## HLSL `StereoSyncCB` (StereoSyncCS.hlsl)

**HLSL File:** [ScreenSpaceShadows/StereoSyncCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpaceShadows/StereoSyncCS.hlsl#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `SkinPerGeometry` (Skin.hlsli)

**HLSL File:** [Skin/Skin.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skin/Skin.hlsli#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DrawParams` (Common.hlsli)

**HLSL File:** [SnowDeformation/Common.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `VRValues` (Common.hlsli)

**HLSL File:** [SnowDeformation/Common.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L45)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `HeightOverlayParams` (SnowDeformationHeightOverlayCS.hlsl)

**HLSL File:** [SnowDeformation/SnowDeformationHeightOverlayCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/SnowDeformationHeightOverlayCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `UpdateParams` (UpdateParams.hlsli)

**HLSL File:** [SnowDeformation/UpdateParams.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/UpdateParams.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

***

## HLSL `PerFrameSSS` (SSSCommon.hlsli)

**HLSL File:** [SubsurfaceScattering/SSSCommon.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SubsurfaceScattering/SSSCommon.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `ShadowUpdateCB` (ShadowUpdate.cs.hlsl)

**HLSL File:** [TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainShadows/ShadowUpdate.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `TreeLodWindCB` (TreeWind.hlsli)

**HLSL File:** [TreeWind/TreeWind.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TreeWind/TreeWind.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CameraMotionVectorsCB` (CameraMotionVectorsPS.hlsl)

**HLSL File:** [Upscaling/CameraMotionVectorsPS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CameraMotionVectorsPS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `ClearHMDMaskCB` (ClearHMDMaskCS.hlsl)

**HLSL File:** [Upscaling/ClearHMDMaskCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/ClearHMDMaskCS.hlsl#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CompositeData` (CompositeRainCS.hlsl)

**HLSL File:** [Upscaling/CompositeRainCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/CompositeRainCS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `JitterCB` (DepthRefractionUpscalePS.hlsl)

**HLSL File:** [Upscaling/DepthRefractionUpscalePS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/DepthRefractionUpscalePS.hlsl#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `UpscalingData` (EncodeTexturesCS.hlsl)

**HLSL File:** [Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/EncodeTexturesCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `JitterCB` (UnderwaterMaskUpscalePS.hlsl)

**HLSL File:** [Upscaling/UnderwaterMaskUpscalePS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/UnderwaterMaskUpscalePS.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DepthCopyConstants` (DepthToPerEyeCS.hlsl)

**HLSL File:** [Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/DepthToPerEyeCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `TemporalSmoothCB` (PeripheryTemporalSmoothCS.hlsl)

**HLSL File:** [Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/PeripheryTemporalSmoothCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BlendCB` (SubrectBlendCS.hlsl)

**HLSL File:** [Upscaling/FoveatedRender/SubrectBlendCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectBlendCS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `StretchCB` (SubrectStretchCS.hlsl)

**HLSL File:** [Upscaling/FoveatedRender/SubrectStretchCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/FoveatedRender/SubrectStretchCS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `CategoryMask` (CategoryMaskCS.hlsl)

**HLSL File:** [Upscaling/NeuralRendering/CategoryMaskCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/CategoryMaskCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `ColorTransfer` (ColorTransfer.hlsli)

**HLSL File:** [Upscaling/NeuralRendering/ColorTransfer.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/ColorTransfer.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 40
*   Status: Unmatched

***

## HLSL `GainReuse` (GainReuseCS.hlsl)

**HLSL File:** [Upscaling/NeuralRendering/GainReuseCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/GainReuseCS.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PeripheralData` (LowResCS.hlsl)

**HLSL File:** [Upscaling/NeuralRendering/LowResCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `LowRes` (LowResCS.hlsl)

**HLSL File:** [Upscaling/NeuralRendering/LowResCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/LowResCS.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `MotionOffset` (MotionOffsetCS.hlsl)

**HLSL File:** [Upscaling/NeuralRendering/MotionOffsetCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/NeuralRendering/MotionOffsetCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `RCASConfig` (RCAS.hlsl)

**HLSL File:** [Upscaling/RCAS/RCAS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Upscaling/RCAS/RCAS.hlsl#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `MediumDispatch` (Integrate.cs.hlsl)

**HLSL File:** [ViewAtmosphere/Integrate.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/Integrate.cs.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `MediumDispatch` (LightScattering.cs.hlsl)

**HLSL File:** [ViewAtmosphere/LightScattering.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ViewAtmosphere/LightScattering.cs.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `ProbeConstants` (DynamicNearClipCS.hlsl)

**HLSL File:** [VR/DynamicNearClipCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/DynamicNearClipCS.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `MatrixBuffer` (InSceneOverlay.vs.hlsl)

**HLSL File:** [VR/InSceneOverlay.vs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/InSceneOverlay.vs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `StereoBlendCB` (StereoBlendCS.hlsl)

**HLSL File:** [VR/StereoBlendCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/StereoBlendCS.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `VRPostProcessCB` (VRPostProcessCS.hlsl)

**HLSL File:** [VR/VRPostProcessCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VR/VRPostProcessCS.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `VRStereoOptParams` (cbuffers.hlsli)

**HLSL File:** [VRStereoOptimizations/cbuffers.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/VRStereoOptimizations/cbuffers.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `ISTAA_NeighborTap` (ISTemporalAA.hlsl)

**HLSL File:** [ISTemporalAA.hlsl:122](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ISTemporalAA.hlsl#L122)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `LandscapeBlend` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:1516](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L1516)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `VTBakeOutput` (Lighting.hlsl)

**HLSL File:** [Lighting.hlsl:1629](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Lighting.hlsl#L1629)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `Variant` (Particle.hlsl)

**HLSL File:** [Particle.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L54)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `ParticleSurface` (Particle.hlsl)

**HLSL File:** [Particle.hlsl:526](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Particle.hlsl#L526)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FlowmapData` (Water.hlsl)

**HLSL File:** [Water.hlsl:611](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L611)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `WaterNormalData` (Water.hlsl)

**HLSL File:** [Water.hlsl:825](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L825)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DiffuseOutput` (Water.hlsl)

**HLSL File:** [Water.hlsl:1113](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Water.hlsl#L1113)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `Display` (AtmosphericOptics.hlsli)

**HLSL File:** [AtmosphericOptics/AtmosphericOptics.hlsli:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/AtmosphericOptics/AtmosphericOptics.hlsli#L87)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `Moon` (AtmosphericOptics.hlsli)

**HLSL File:** [AtmosphericOptics/AtmosphericOptics.hlsli:505](https://github.com/doodlum/skyrim-community-shaders/blob/dev/AtmosphericOptics/AtmosphericOptics.hlsli#L505)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CullGroup` (GrassInstance.hlsli)

**HLSL File:** [Common/GrassInstance.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassInstance.hlsli#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `InstanceLighting` (GrassInstance.hlsli)

**HLSL File:** [Common/GrassInstance.hlsli:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassInstance.hlsli#L60)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `FieldData` (GrassWindSpring.hlsli)

**HLSL File:** [Common/GrassWindSpring.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/GrassWindSpring.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `FieldData` (TreeWindSpring.hlsli)

**HLSL File:** [Common/TreeWindSpring.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TreeWindSpring.hlsli#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `QuadData` (LandscapeSeams.hlsli)

**HLSL File:** [Common/LandscapeSeams.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LandscapeSeams.hlsli#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `DirectContext` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `IndirectContext` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L39)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DirectLightingOutput` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L46)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `IndirectLobeWeights` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L56)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `MaterialProperties` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L78)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 34
*   Status: Unmatched

***

## HLSL `ProjectedLayer` (LightingCommon.hlsli)

**HLSL File:** [Common/LightingCommon.hlsli:168](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/LightingCommon.hlsli#L168)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `NativeVisibilityContext` (NativeLightShadows.hlsli)

**HLSL File:** [Common/NativeLightShadows.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/NativeLightShadows.hlsli#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Mapping` (NeuralRenderingPeripheral.hlsli)

**HLSL File:** [Common/NeuralRenderingPeripheral.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/NeuralRenderingPeripheral.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `Footprint` (NeuralRenderingPeripheralPreparation.hlsli)

**HLSL File:** [Common/NeuralRenderingPeripheralPreparation.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/NeuralRenderingPeripheralPreparation.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GuideDonor` (NeuralRenderingPeripheralPreparation.hlsli)

**HLSL File:** [Common/NeuralRenderingPeripheralPreparation.hlsli:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/NeuralRenderingPeripheralPreparation.hlsli#L61)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `ThinSurface` (PBR.hlsli)

**HLSL File:** [Common/PBR.hlsli:173](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/PBR.hlsli#L173)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `FuzzLTC` (PBRMath.hlsli)

**HLSL File:** [Common/PBRMath.hlsli:360](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/PBRMath.hlsli#L360)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `FuzzLayer` (PBRMath.hlsli)

**HLSL File:** [Common/PBRMath.hlsli:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/PBRMath.hlsli#L370)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `NoiseCell` (Random.hlsli)

**HLSL File:** [Common/Random.hlsli:299](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Random.hlsli#L299)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (ShadowSampling.hlsli)

**HLSL File:** [Common/ShadowSampling.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ShadowSampling.hlsli#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (ApShadow.hlsli)

**HLSL File:** [PhysicalSky/ApShadow.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ApShadow.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (UpdateProbesCS.hlsl)

**HLSL File:** [Skylighting/UpdateProbesCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Skylighting/UpdateProbesCS.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `SnowCoverSettings` (SharedData.hlsli)

**HLSL File:** [Common/SharedData.hlsli:866](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/SharedData.hlsli#L866)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 39
*   Status: Unmatched

***

## HLSL `TransientImpulseSample` (TransientWindImpulse.hlsli)

**HLSL File:** [Common/TransientWindImpulse.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TransientWindImpulse.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `TransientWindSource` (TransientWindTypes.hlsli)

**HLSL File:** [Common/TransientWindTypes.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TransientWindTypes.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `SamplePositions` (TreeWind.hlsli)

**HLSL File:** [Common/TreeWind.hlsli:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TreeWind.hlsli#L152)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `Sample` (TreeWind.hlsli)

**HLSL File:** [Common/TreeWind.hlsli:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/TreeWind.hlsli#L177)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Grid` (ViewAtmosphere.hlsli)

**HLSL File:** [Common/ViewAtmosphere.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewAtmosphere.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Grid` (CloudAmbient.hlsli)

**HLSL File:** [PhysicalSky/CloudAmbient.hlsli:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Medium` (ViewAtmosphere.hlsli)

**HLSL File:** [Common/ViewAtmosphere.hlsli:92](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/ViewAtmosphere.hlsli#L92)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `EyeUV` (VR.hlsli)

**HLSL File:** [Common/VR.hlsli:118](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/VR.hlsli#L118)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `StereoBilateralResult` (VRReproject.hlsli)

**HLSL File:** [Common/VRReproject.hlsli:267](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/VRReproject.hlsli#L267)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `StereoSyncParams` (VRReproject.hlsli)

**HLSL File:** [Common/VRReproject.hlsli:393](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/VRReproject.hlsli#L393)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `WindTuning` (WindFieldTypes.hlsli)

**HLSL File:** [Common/WindFieldTypes.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindFieldTypes.hlsli#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `WindSample` (WindFieldTypes.hlsli)

**HLSL File:** [Common/WindFieldTypes.hlsli:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindFieldTypes.hlsli#L31)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `Components` (WindFieldTypes.hlsli)

**HLSL File:** [Common/WindFieldTypes.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindFieldTypes.hlsli#L39)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `Field` (WindFieldTypes.hlsli)

**HLSL File:** [Common/WindFieldTypes.hlsli:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/WindFieldTypes.hlsli#L49)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `GlintCachedVars` (Glints2023.hlsli)

**HLSL File:** [Common/Glints/Glints2023.hlsli:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Common/Glints/Glints2023.hlsli#L215)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Detail` (DetailMaps.hlsli)

**HLSL File:** [DetailMaps/DetailMaps.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DetailMaps/DetailMaps.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CaptureLightingState` (CaptureCommon.hlsli)

**HLSL File:** [DynamicCubemaps/CaptureCommon.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/DynamicCubemaps/CaptureCommon.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (ApplyVolumetricRaysPS.hlsl)

**HLSL File:** [Effects11/ApplyVolumetricRaysPS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/ApplyVolumetricRaysPS.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (QuadVS.hlsl)

**HLSL File:** [Effects11/QuadVS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/QuadVS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (RaymarchVolumetricRaysPS.hlsl)

**HLSL File:** [Effects11/RaymarchVolumetricRaysPS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/RaymarchVolumetricRaysPS.hlsl#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (SunRaysPS.hlsl)

**HLSL File:** [Effects11/SunRaysPS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/SunRaysPS.hlsl#L39)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_INPUT_POST` (QuadVS.hlsl)

**HLSL File:** [Effects11/QuadVS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Effects11/QuadVS.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `StochasticOffsets` (ExtendedMaterials.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterials.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterials.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `StochasticOffsets` (TerrainVariation.hlsli)

**HLSL File:** [TerrainVariation/TerrainVariation.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainVariation/TerrainVariation.hlsli#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DisplacementParams` (ExtendedMaterials.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterials.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterials.hlsli#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `ParallaxShadowRay` (ExtendedMaterialsHeightPyramid.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsHeightPyramid.hlsli:95](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsHeightPyramid.hlsli#L95)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `TerrainHeightBlend` (ExtendedMaterialsTerrain.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsTerrain.hlsli:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrain.hlsli#L94)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `TerrainHeightUnits` (ExtendedMaterialsTerrain.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsTerrain.hlsli:255](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrain.hlsli#L255)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `TerrainParallaxView` (ExtendedMaterialsTerrain.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsTerrain.hlsli:278](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrain.hlsli#L278)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `Result` (ExtendedMaterialsTerrainVT.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli:84](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli#L84)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `HeightPage` (ExtendedMaterialsTerrainVT.hlsli)

**HLSL File:** [ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli:217](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/ExtendedMaterialsTerrainVT.hlsli#L217)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VSOut` (TerrainVTLodBake.ps.hlsl)

**HLSL File:** [ExtendedMaterials/TerrainVTLodBake.ps.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/TerrainVTLodBake.ps.hlsl#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PSOut` (TerrainVTLodBake.ps.hlsl)

**HLSL File:** [ExtendedMaterials/TerrainVTLodBake.ps.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ExtendedMaterials/TerrainVTLodBake.ps.hlsl#L49)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `BoundingBoxPacked` (CollisionUpdateCS.hlsl)

**HLSL File:** [GrassCollision/CollisionUpdateCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CollisionShapePacked` (CollisionUpdateCS.hlsl)

**HLSL File:** [GrassCollision/CollisionUpdateCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassCollision/CollisionUpdateCS.hlsl#L31)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CullBucket` (GrassCullingCS.hlsl)

**HLSL File:** [GrassOptimizations/GrassCullingCS.hlsl:69](https://github.com/doodlum/skyrim-community-shaders/blob/dev/GrassOptimizations/GrassCullingCS.hlsl#L69)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `DiffuseIBLTerms` (IBL.hlsli)

**HLSL File:** [IBL/IBL.hlsli:149](https://github.com/doodlum/skyrim-community-shaders/blob/dev/IBL/IBL.hlsli#L149)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Vertex` (OpeningShell.hlsl)

**HLSL File:** [InteriorSun/OpeningShell.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/OpeningShell.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Vertex` (beam.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/beam.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `Vertex` (ghost.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/ghost.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/ghost.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `Vertex` (OrthographicHeightUpdate.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Region` (PhysicalOpenings.hlsl)

**HLSL File:** [InteriorSun/PhysicalOpenings.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L34)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `OpeningVertex` (PhysicalOpenings.hlsl)

**HLSL File:** [InteriorSun/PhysicalOpenings.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/PhysicalOpenings.hlsl#L377)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PaneVertex` (WindowShadow.hlsl)

**HLSL File:** [InteriorSun/WindowShadow.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/InteriorSun/WindowShadow.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `ClusterAABB` (Common.hlsli)

**HLSL File:** [LightLimitFix/Common.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/Common.hlsli#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Light` (Common.hlsli)

**HLSL File:** [LightLimitFix/Common.hlsli:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/Common.hlsli#L46)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `LightGrid` (Common.hlsli)

**HLSL File:** [LightLimitFix/Common.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/Common.hlsli#L39)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `LLFDebugInfo` (Common.hlsli)

**HLSL File:** [LightLimitFix/Common.hlsli:76](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/Common.hlsli#L76)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `ShadowLightData` (LightLimitFix.hlsli)

**HLSL File:** [LightLimitFix/LightLimitFix.hlsli:159](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LightLimitFix/LightLimitFix.hlsli#L159)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `Input` (Caster.hlsl)

**HLSL File:** [LODShadows/Caster.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Output` (Caster.hlsl)

**HLSL File:** [LODShadows/Caster.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/Caster.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `RayProjection` (LODShadows.hlsli)

**HLSL File:** [LODShadows/LODShadows.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/LODShadows/LODShadows.hlsli#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SceneOutput` (BackgroundBlurComposite.hlsl)

**HLSL File:** [Menu/BackgroundBlurComposite.hlsl:85](https://github.com/doodlum/skyrim-community-shaders/blob/dev/Menu/BackgroundBlurComposite.hlsl#L85)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PhysicalBloodOwnedSplat` (PhysicalBloodCommon.hlsli)

**HLSL File:** [PhysicalBlood/PhysicalBloodCommon.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodCommon.hlsli#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `VertexOutput` (PhysicalBloodShared.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodShared.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodShared.hlsl#L133)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `VertexOutput` (PhysicalLeavesShared.hlsl)

**HLSL File:** [PhysicalLeaves/PhysicalLeavesShared.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalLeaves/PhysicalLeavesShared.hlsl#L38)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `VertexOutput` (PhysicalSnowShared.hlsl)

**HLSL File:** [PhysicalSnow/PhysicalSnowShared.hlsl:81](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/PhysicalSnowShared.hlsl#L81)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `VertexOutput` (NativeParticleRender.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleRender.hlsl#L46)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SSPPParticleExitEvent` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:257](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L257)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `TrailCurve` (PhysicalBloodWeaponEmitterNewbornCS.hlsl)

**HLSL File:** [PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalBlood/PhysicalBloodWeaponEmitterNewbornCS.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SSPPParticleAuxState` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:233](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L233)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `ShadowRayData` (ApShadow.hlsli)

**HLSL File:** [PhysicalSky/ApShadow.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/ApShadow.hlsli#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `MiddleEnvironment` (CloudAmbient.hlsli)

**HLSL File:** [PhysicalSky/CloudAmbient.hlsli:174](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudAmbient.hlsli#L174)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BoundaryVertex` (CloudBoundary.hlsl)

**HLSL File:** [PhysicalSky/CloudBoundary.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudBoundary.hlsl#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CloudAmbient` (CloudLighting.hlsli)

**HLSL File:** [PhysicalSky/CloudLighting.hlsli:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudLighting.hlsli#L53)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `CloudMsProfile` (CloudLighting.hlsli)

**HLSL File:** [PhysicalSky/CloudLighting.hlsli:228](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudLighting.hlsli#L228)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `NoiseBand` (CloudNoiseGenerate.cs.hlsl)

**HLSL File:** [PhysicalSky/CloudNoiseGenerate.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudNoiseGenerate.cs.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CloudReflectionLayer` (CloudReflection.hlsli)

**HLSL File:** [PhysicalSky/CloudReflection.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudReflection.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CloudReflectionRay` (CloudReflection.hlsli)

**HLSL File:** [PhysicalSky/CloudReflection.hlsli:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudReflection.hlsli#L89)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `CloudTemporalSample` (CloudTemporal.hlsli)

**HLSL File:** [PhysicalSky/CloudTemporal.hlsli:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudTemporal.hlsli#L134)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CloudSurfaceAccumulator` (CloudTemporal.hlsli)

**HLSL File:** [PhysicalSky/CloudTemporal.hlsli:211](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudTemporal.hlsli#L211)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `CloudDispatch` (CloudTemporal.hlsli)

**HLSL File:** [PhysicalSky/CloudTemporal.hlsli:357](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudTemporal.hlsli#L357)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `VoxelCloudData` (CloudVoxel.hlsli)

**HLSL File:** [PhysicalSky/CloudVoxel.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudVoxel.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VoxelViewDispatch` (CloudVoxelView.hlsli)

**HLSL File:** [PhysicalSky/CloudVoxelView.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/CloudVoxelView.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `LightningSegment` (LightningView.hlsli)

**HLSL File:** [PhysicalSky/LightningView.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/LightningView.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MiddleInterval` (MidCloud.hlsli)

**HLSL File:** [PhysicalSky/MidCloud.hlsli:224](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/MidCloud.hlsli#L224)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CloudStormParcel` (StormData.hlsli)

**HLSL File:** [PhysicalSky/StormData.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormData.hlsli#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CloudStormData` (StormData.hlsli)

**HLSL File:** [PhysicalSky/StormData.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/StormData.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `CloudLayer` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L51)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `LocalNdfModelSample` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:258](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L258)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CloudRaySegments` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:597](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L597)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `NDFInfo` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:673](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L673)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 23
*   Status: Unmatched

***

## HLSL `CloudDensityContext` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:805](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L805)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `VolumetricCloudResult` (Volumetrics.cs.hlsl)

**HLSL File:** [PhysicalSky/Volumetrics.cs.hlsl:983](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSky/Volumetrics.cs.hlsl#L983)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SurveySample` (ElevatedSurvey.hlsl)

**HLSL File:** [PhysicalSnow/ElevatedSurvey.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/ElevatedSurvey.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SnowTerminal` (SnowTerminal.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/SnowTerminal.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/SnowTerminal.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Exchange` (SnowRedistribution.hlsl)

**HLSL File:** [PhysicalSnow/SnowRedistribution.hlsl:138](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PhysicalSnow/SnowRedistribution.hlsl#L138)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SnowNode` (TransportState.hlsli)

**HLSL File:** [SnowDeformation/TransportState.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/TransportState.hlsli#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `FullscreenTriangleVSOutput` (fullscreen.hlsli)

**HLSL File:** [PostProcessing/fullscreen.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/fullscreen.hlsli#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DisplayTransformLutSlotCB` (Apply.hlsli)

**HLSL File:** [PostProcessing/ColorGrading/Apply.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Apply.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `FinishingLutSlotCB` (Apply.hlsli)

**HLSL File:** [PostProcessing/ColorGrading/Apply.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Apply.hlsli#L34)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `ColorGradingVSOutput` (colorgrading.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/colorgrading.hlsl:913](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L913)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `ColorGradingMirrorOutput` (colorgrading.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/colorgrading.hlsl:977](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/colorgrading.hlsl#L977)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GTToneMappingCurveV2` (GT7ToneMapping.hlsli)

**HLSL File:** [PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli#L73)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `GT7ToneMapper` (GT7ToneMapping.hlsli)

**HLSL File:** [PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli:270](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli#L270)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `OpenDRTConfig` (OpenDRTConfig.hlsli)

**HLSL File:** [PostProcessing/ColorGrading/Include/OpenDRTConfig.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/OpenDRTConfig.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 72
*   Status: Unmatched

***

## HLSL `EncodingParams` (arri.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/Include/renodx/color/arri.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/renodx/color/arri.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `ODTConfig` (aces.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/Include/renodx/tonemap/aces.hlsl:203](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/renodx/tonemap/aces.hlsl#L203)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `Psycho35Reference` (psychov\_35.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/Include/renodx/tonemap/psychov\_35.hlsl:83](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/renodx/tonemap/psychov_35.hlsl#L83)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `Psycho35Sample` (psychov\_35.hlsl)

**HLSL File:** [PostProcessing/ColorGrading/Include/renodx/tonemap/psychov\_35.hlsl:96](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/ColorGrading/Include/renodx/tonemap/psychov_35.hlsl#L96)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `FocusInfo` (dof.cs.hlsl)

**HLSL File:** [PostProcessing/DoF/dof.cs.hlsl:212](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L212)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `AdaptiveBokehSample` (dof.cs.hlsl)

**HLSL File:** [PostProcessing/DoF/dof.cs.hlsl:719](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/DoF/dof.cs.hlsl#L719)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `GhostColor` (beam.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensFlare/beam.hlsl:322](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/beam.hlsl#L322)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Source` (optics.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/optics.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Job` (optics.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/optics.hlsli:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L47)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Bundle` (optics.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/optics.hlsli:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GhostPath` (optics.hlsli)

**HLSL File:** [PostProcessing/PhysicalLensFlare/optics.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensFlare/optics.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `DiffractionSource` (diffraction\_image.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `RayInput` (trace.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `RayOutput` (trace.cs.hlsl)

**HLSL File:** [PostProcessing/PhysicalLensImaging/trace.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `DropLightSource` (DropLight.hlsli)

**HLSL File:** [RealRain/DropLight.hlsli:189](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/DropLight.hlsli#L189)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `RayLights` (DropLight.hlsli)

**HLSL File:** [RealRain/DropLight.hlsli:225](https://github.com/doodlum/skyrim-community-shaders/blob/dev/RealRain/DropLight.hlsli#L225)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `Instance` (OccluderBoxVS.hlsl)

**HLSL File:** [ReverseZ/OccluderBoxVS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ReverseZ/OccluderBoxVS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `WaterSurface` (OrthographicHeightCapture.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CaptureOutput` (OrthographicHeightCapture.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightCapture.hlsl#L87)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `ClippedVertex` (OrthographicHeightUpdate.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/OrthographicHeightUpdate.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `ActorSurfaceRecord` (ActorSurfaceRecord.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorSurfaceRecord.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorSurfaceRecord.hlsli#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CoatingReferenceVertex` (ActorGeneratedUV.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CoatingBindVertex` (ActorGeneratedUV.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CoatingTriangle` (ActorGeneratedUV.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorGeneratedUV.hlsli#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `Fragment` (ActorLookup.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `Brush` (ActorLookup.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl:155](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Actors/ActorLookup.hlsl#L155)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PixelOutput` (DeferredPixelOutput.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/DeferredPixelOutput.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/DeferredPixelOutput.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SSPPRenderClass` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:280](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L280)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SSPPMaintenanceDecision` (ParticleBuiltinMaintenanceCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl:201](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleBuiltinMaintenanceCS.hlsl#L201)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `SSPPParticleReference` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:227](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L227)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SSPPSimulationProfile` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:97](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L97)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 25
*   Status: Unmatched

***

## HLSL `SSPPRouteDescriptor` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:244](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L244)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `SSPPScalarDistribution` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:90](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L90)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `SSPPCollisionRule` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L133)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `SSPPParticleTemplate` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:156](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L156)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `SSPPParticleFeature` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:169](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L169)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `SSPPBurstRequest` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:175](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L175)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

***

## HLSL `SSPPEmissionChunk` (ParticleCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli:214](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleCommon.hlsli#L214)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `DebugVertexOutput` (ParticleDebug.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleDebug.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SSPPEmitterCommand` (ParticleEmitterCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:79](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L79)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `SSPPPersistentEmitter` (ParticleEmitterCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L45)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 20
*   Status: Unmatched

***

## HLSL `SSPPEmissionProfile` (ParticleEmitterCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `SSPPEmitterHandle` (ParticleEmitterCommon.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleEmitterCommon.hlsli#L87)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `STSimulationWind` (ParticleSimulationCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl:195](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/ParticleSimulationCS.hlsl#L195)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `STAir` (TransportWind.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/TransportWind.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/TransportWind.hlsli#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `SSPPActorCapsule` (ActorCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `SSPPActor` (ActorCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SSPPActorHit` (ActorCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ActorCollision.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `SSPPCollisionCandidate` (ParticleCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/ParticleCollision.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `SSPPVegetationSample` (VegetationCollision.hlsli)

**HLSL File:** [ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Core/Collision/VegetationCollision.hlsli#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `VoxelPoint` (VoxelDebug.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CubeVertex` (VoxelDebug.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/VoxelDebug.hlsl#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CellData` (WindFieldLocalPressureCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldLocalPressureCS.hlsl#L60)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `ForceSource` (WindFieldUpdateCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/Fields/WindFieldUpdateCS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `NativeParticle` (NativeParticleNewbornCS.hlsl)

**HLSL File:** [ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/ScreenSpacePhysicalParticles/NativeParticles/NativeParticleNewbornCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `ControlPoint` (Common.hlsli)

**HLSL File:** [SnowDeformation/Common.hlsli:305](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L305)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `DomainOutput` (Common.hlsli)

**HLSL File:** [SnowDeformation/Common.hlsli:362](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L362)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PatchConstants` (Common.hlsli)

**HLSL File:** [SnowDeformation/Common.hlsli:373](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/Common.hlsli#L373)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SDMaterial` (MaterialCoverage.hlsli)

**HLSL File:** [SnowDeformation/MaterialCoverage.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/SnowDeformation/MaterialCoverage.hlsli#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `ShadowColumn` (TerrainShadows.hlsli)

**HLSL File:** [TerrainShadows/TerrainShadows.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainShadows/TerrainShadows.hlsli#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `StochasticCorner` (TerrainVariation.hlsli)

**HLSL File:** [TerrainVariation/TerrainVariation.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/TerrainVariation/TerrainVariation.hlsli#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `WallRainProjection` (WetnessEffects.hlsli)

**HLSL File:** [WetnessEffects/WetnessEffects.hlsli:220](https://github.com/doodlum/skyrim-community-shaders/blob/dev/WetnessEffects/WetnessEffects.hlsli#L220)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `WallRainState` (WetnessEffects.hlsli)

**HLSL File:** [WetnessEffects/WetnessEffects.hlsli:469](https://github.com/doodlum/skyrim-community-shaders/blob/dev/WetnessEffects/WetnessEffects.hlsli#L469)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `SurfaceWetnessState` (WetnessEffects.hlsli)

**HLSL File:** [WetnessEffects/WetnessEffects.hlsli:572](https://github.com/doodlum/skyrim-community-shaders/blob/dev/WetnessEffects/WetnessEffects.hlsli#L572)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched
