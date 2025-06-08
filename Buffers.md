<!--
DEBUG INFORMATION (hidden):
DEBUG: SpecularMapFilterSettings vs SpecularMapFilterSettingsCB: field_diff_count=1, min_fields=1, diff_ratio=1.0, score=0.7438461538461538
DEBUG: UpdateData vs UpdateCubemapCB: field_diff_count=2, min_fields=1, diff_ratio=2.0, score=0.7752000000000001
DEBUG: CollisionData vs CollisionData: field_diff_count=0, min_fields=1, diff_ratio=0.0, score=1.1025
DEBUG: CollisionData vs CollisionData: field_diff_count=0, min_fields=1, diff_ratio=0.0, score=1.0
DEBUG: GrassCollisionPerFrame vs PerFrame: field_diff_count=1, min_fields=2, diff_ratio=0.5, score=0.827
DEBUG: PerFrame vs RaymarchCB: field_diff_count=3, min_fields=9, diff_ratio=0.3333333333333333, score=0.6516666666666666
DEBUG: ClusterAABB vs ClusterAABB: field_diff_count=0, min_fields=2, diff_ratio=0.0, score=1.1025
DEBUG: LightGrid vs LightGrid: field_diff_count=0, min_fields=2, diff_ratio=0.0, score=1.2127500000000002
DEBUG: StrictLightData vs StrictLightDataCB: field_diff_count=2, min_fields=2, diff_ratio=1.0, score=0.7048026315789474
DEBUG: SSGICB vs SSGICB: field_diff_count=0, min_fields=28, diff_ratio=0.0, score=1.1056500000000002
DEBUG: PerFrameSSS vs BlurCB: field_diff_count=3, min_fields=4, diff_ratio=0.75, score=0.5710084033613445
DEBUG: ShadowUpdateCB vs ShadowUpdateCB: field_diff_count=1, min_fields=6, diff_ratio=0.16666666666666666, score=1.1025
DEBUG: PerGeometry vs PerGeometry: field_diff_count=3, min_fields=12, diff_ratio=0.25, score=0.8411170212765957
DEBUG: PerShader vs PermutationCB: field_diff_count=0, min_fields=4, diff_ratio=0.0, score=0.8090909090909091
DEBUG: SharedData vs SharedDataCB: field_diff_count=5, min_fields=13, diff_ratio=0.38461538461538464, score=0.9186926961926963
DEBUG: GrassLightingSettings vs Settings: field_diff_count=2, min_fields=5, diff_ratio=0.4, score=0.9607500000000001
DEBUG: TerraOccSettings vs PerFrame: field_diff_count=1, min_fields=4, diff_ratio=0.25, score=0.7749999999999999
DEBUG: LightLimitFixSettings vs PerFrame: field_diff_count=2, min_fields=4, diff_ratio=0.5, score=0.6333793103448276
DEBUG: WetnessEffectsSettings vs PerFrame: field_diff_count=9, min_fields=30, diff_ratio=0.3, score=0.6401666666666666
DEBUG: CloudShadowsSettings vs Settings: field_diff_count=1, min_fields=1, diff_ratio=1.0, score=1.15185
DEBUG: LODBlendingSettings vs Settings: field_diff_count=1, min_fields=4, diff_ratio=0.25, score=0.95025
DEBUG: HairSpecularSettings vs Settings: field_diff_count=4, min_fields=11, diff_ratio=0.36363636363636365, score=0.9760227272727274
DEBUG: TerrainVariationSettings vs Settings: field_diff_count=1, min_fields=7, diff_ratio=0.14285714285714285, score=1.00275
DEBUG: IBLSettings vs Settings: field_diff_count=0, min_fields=5, diff_ratio=0.0, score=1.0521
DEBUG: GrassLightingSettings vs Settings: field_diff_count=2, min_fields=5, diff_ratio=0.4, score=0.915
DEBUG: TerraOccSettings vs PerFrame: field_diff_count=1, min_fields=4, diff_ratio=0.25, score=0.7749999999999999
DEBUG: LightLimitFixSettings vs PerFrame: field_diff_count=2, min_fields=4, diff_ratio=0.5, score=0.6333793103448276
DEBUG: WetnessEffectsSettings vs PerFrame: field_diff_count=9, min_fields=30, diff_ratio=0.3, score=0.6401666666666666
DEBUG: CloudShadowsSettings vs Settings: field_diff_count=1, min_fields=1, diff_ratio=1.0, score=1.097
DEBUG: LODBlendingSettings vs Settings: field_diff_count=1, min_fields=4, diff_ratio=0.25, score=0.905
DEBUG: HairSpecularSettings vs Settings: field_diff_count=4, min_fields=11, diff_ratio=0.36363636363636365, score=0.9295454545454547
DEBUG: TerrainVariationSettings vs Settings: field_diff_count=1, min_fields=7, diff_ratio=0.14285714285714285, score=0.9550000000000001
DEBUG: IBLSettings vs Settings: field_diff_count=0, min_fields=5, diff_ratio=0.0, score=1.002
-->

# Buffer Table (generated on 2025-06-08 01:15:35)
|Register|       Feature       |               Type              |                 Name                 |                                                                                                                  File                                                                                                                  |Shaders|                              Struct Analysis                              |
|--------|---------------------|---------------------------------|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|---------------------------------------------------------------------------|
|   b0   |   Light Limit Fix   |            `cbuffer`            |               PerFrame               |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L3)          | P+V+VR|             [Unmatched](#hlsl-perframe-clusterbuildingcshlsl)             |
|   b0   |   Light Limit Fix   |            `cbuffer`            |               PerFrame               |           [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L3)           | P+V+VR|              [Unmatched](#hlsl-perframe-clustercullingcshlsl)             |
|   b0   |                     |            `cbuffer`            |               PerFrame               |                                           [package/Shaders/CopyShadowDataCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L19)                                           | P+V+VR|              [Unmatched](#hlsl-perframe-copyshadowdatacshlsl)             |
|   b0   |                     |            `cbuffer`            |               PerFrame               |                                                  [package/Shaders/RunGrass.hlsl:368](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L368)                                                  | P+V+VR|                  [Unmatched](#hlsl-perframe-rungrasshlsl)                 |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                               [package/Shaders/DistantTree.hlsl:137](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L137)                                               | P+V+VR|              [Unmatched](#hlsl-pertechnique-distanttreehlsl)              |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                                    [package/Shaders/Effect.hlsl:458](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L458)                                                    | P+V+VR|                 [Unmatched](#hlsl-pertechnique-effecthlsl)                |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                             [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L34)                             | P+V+VR|     [Unmatched](#hlsl-pertechnique-isvolumetriclightinggeneratecshlsl)    |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                              [package/Shaders/ISVolumetricLightingRaymarchCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L8)                              | P+V+VR|     [Unmatched](#hlsl-pertechnique-isvolumetriclightingraymarchcshlsl)    |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                                  [package/Shaders/Lighting.hlsl:603](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L603)                                                  | P+V+VR|                [Unmatched](#hlsl-pertechnique-lightinghlsl)               |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                                   [package/Shaders/Particle.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L38)                                                   | P+V+VR|                [Unmatched](#hlsl-pertechnique-particlehlsl)               |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                                   [package/Shaders/Utility.hlsl:314](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L314)                                                   | P+V+VR|                [Unmatched](#hlsl-pertechnique-utilityhlsl)                |
|   b0   |                     |            `cbuffer`            |             PerTechnique             |                                                     [package/Shaders/Water.hlsl:330](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L330)                                                     | P+V+VR|                 [Unmatched](#hlsl-pertechnique-waterhlsl)                 |
|   b0   |   Terrain Shadows   |            `cbuffer`            |            ShadowUpdateCB            |            [features/Terrain Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L4)            | P+V+VR|  [Mismatched (`ShadowUpdateCB`)](#hlsl-shadowupdatecb-shadowupdatecshlsl) |
|   b0   |   Dynamic Cubemaps  |            `cbuffer`            |       SpecularMapFilterSettings      |    [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L15)    | P+V+VR|   [Unmatched](#hlsl-specularmapfiltersettings-specularirradiancecshlsl)   |
|   b0   |   Dynamic Cubemaps  |            `cbuffer`            |              UpdateData              |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl#L53)         | P+V+VR|             [Unmatched](#hlsl-updatedata-updatecubemapcshlsl)             |
|   b1   | Screen-Space Shadows|            `cbuffer`            |               PerFrame               |       [features/Screen-Space Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen-Space%20Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L10)       | P+V+VR|                 [Unmatched](#hlsl-perframe-raymarchcshlsl)                |
|   b1   |                     |            `cbuffer`            |               PerFrame2              |                                           [package/Shaders/CopyShadowDataCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L28)                                           | P+V+VR|             [Unmatched](#hlsl-perframe2-copyshadowdatacshlsl)             |
|   b1   |Subsurface Scattering|            `cbuffer`            |              PerFrameSSS             | [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L9) | P+V+VR|             [Unmatched](#hlsl-perframesss-separablessscshlsl)             |
|   b1   |                     |            `cbuffer`            |              PerMaterial             |                                                    [package/Shaders/Effect.hlsl:465](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L465)                                                    | P+V+VR|                 [Unmatched](#hlsl-permaterial-effecthlsl)                 |
|   b1   |                     |            `cbuffer`            |              PerMaterial             |                                                  [package/Shaders/Lighting.hlsl:610](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L610)                                                  | P+V+VR|                [Unmatched](#hlsl-permaterial-lightinghlsl)                |
|   b1   |                     |            `cbuffer`            |              PerMaterial             |                                                  [package/Shaders/RunGrass.hlsl:436](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L436)                                                  | P+V+VR|                [Unmatched](#hlsl-permaterial-rungrasshlsl)                |
|   b1   |                     |            `cbuffer`            |              PerMaterial             |                                                   [package/Shaders/Utility.hlsl:323](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L323)                                                   | P+V+VR|                 [Unmatched](#hlsl-permaterial-utilityhlsl)                |
|   b1   |                     |            `cbuffer`            |              PerMaterial             |                                                     [package/Shaders/Water.hlsl:347](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L347)                                                     | P+V+VR|                  [Unmatched](#hlsl-permaterial-waterhlsl)                 |
|   b1   |   Screen Space GI   |            `cbuffer`            |                SSGICB                |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/common.hlsli#L26)                   | P+V+VR|                    [`SSGICB`](#hlsl-ssgicb-commonhlsli)                   |
|   b10  |                     |            `cbuffer`            |              BonesBuffer             |                                             [package/Shaders/Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Skinned.hlsli#L9)                                             | P+V+VR|                [Unmatched](#hlsl-bonesbuffer-skinnedhlsli)                |
|   b11  |                     |            `cbuffer`            |          AlphaTestRefBuffer          |                                                  [package/Shaders/Lighting.hlsl:697](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L697)                                                  | P+V+VR|             [Unmatched](#hlsl-alphatestrefbuffer-lightinghlsl)            |
|   b11  |                     |            `cbuffer`            |            AlphaTestRefCB            |                                               [package/Shaders/DistantTree.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L124)                                               | P+V+VR|             [Unmatched](#hlsl-alphatestrefcb-distanttreehlsl)             |
|   b11  |                     |            `cbuffer`            |            AlphaTestRefCB            |                                                    [package/Shaders/Effect.hlsl:452](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L452)                                                    | P+V+VR|                [Unmatched](#hlsl-alphatestrefcb-effecthlsl)               |
|   b11  |                     |            `cbuffer`            |            AlphaTestRefCB            |                                                  [package/Shaders/RunGrass.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L385)                                                  | P+V+VR|               [Unmatched](#hlsl-alphatestrefcb-rungrasshlsl)              |
|   b11  |                     |            `cbuffer`            |            AlphaTestRefCB            |                                                       [package/Shaders/Sky.hlsl:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L177)                                                       | P+V+VR|                 [Unmatched](#hlsl-alphatestrefcb-skyhlsl)                 |
|   b11  |                     |            `cbuffer`            |            AlphaTestRefCB            |                                                   [package/Shaders/Utility.hlsl:361](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L361)                                                   | P+V+VR|               [Unmatched](#hlsl-alphatestrefcb-utilityhlsl)               |
|   b11  |                     |            `cbuffer`            |         IndexedTexcoordBuffer        |                                                    [package/Shaders/Effect.hlsl:150](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L150)                                                    | P+V+VR|            [Unmatched](#hlsl-indexedtexcoordbuffer-effecthlsl)            |
|   b12  |                     |            `cbuffer`            |               PerFrame               |                                               [package/Shaders/DistantTree.hlsl:130](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L130)                                               | P+V+VR|                [Unmatched](#hlsl-perframe-distanttreehlsl)                |
|   b12  |                     |            `cbuffer`            |               PerFrame               |                                         [package/Shaders/Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/FrameBuffer.hlsli#L7)                                         | P+V+VR|                [Unmatched](#hlsl-perframe-framebufferhlsli)               |
|   b12  |                     |            `cbuffer`            |              VS_PerFrame             |                                                     [package/Shaders/Effect.hlsl:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L94)                                                     | P+V+VR|                 [Unmatched](#hlsl-vs_perframe-effecthlsl)                 |
|   b12  |                     |            `cbuffer`            |              VS_PerFrame             |                                                  [package/Shaders/Lighting.hlsl:161](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L161)                                                  | P+V+VR|                [Unmatched](#hlsl-vs_perframe-lightinghlsl)                |
|   b13  |                     |            `cbuffer`            |               VRValues               |                                                 [package/Shaders/Common/VR.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/VR.hlsli#L12)                                                 | P+V+VR|                    [Unmatched](#hlsl-vrvalues-vrhlsli)                    |
|   b2   |                     |            `cbuffer`            |               PerFrame3              |                                           [package/Shaders/CopyShadowDataCS.hlsl:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L78)                                           | P+V+VR|                                                                           |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                              [package/Shaders/BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L63)                                              | P+V+VR|              [Unmatched](#hlsl-pergeometry-bloodsplatterhlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                [package/Shaders/DistantTree.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L48)                                                | P+V+VR|               [Unmatched](#hlsl-pergeometry-distanttreehlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                    [package/Shaders/Effect.hlsl:472](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L472)                                                    | P+V+VR|                 [Unmatched](#hlsl-pergeometry-effecthlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L45)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-isalphablendhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                         [package/Shaders/ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L20)                                         | P+V+VR|           [Unmatched](#hlsl-pergeometry-isapplyreflectionshlsl)           |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L29)                                  | P+V+VR|        [Unmatched](#hlsl-pergeometry-isapplyvolumetriclightinghlsl)       |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                     [package/Shaders/ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L19)                                                     | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isblurhlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                     [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L18)                     | P+V+VR| [Unmatched](#hlsl-pergeometry-iscompositelensflarevolumetriclightinghlsl) |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                     [package/Shaders/ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCopy.hlsl#L20)                                                     | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iscopyhlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                             [package/Shaders/ISDepthOfField.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L24)                                             | P+V+VR|             [Unmatched](#hlsl-pergeometry-isdepthoffieldhlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                             [package/Shaders/ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L18)                                             | P+V+VR|             [Unmatched](#hlsl-pergeometry-isdoublevisionhlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L21)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-isdownsamplehlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                      [package/Shaders/ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISExp.hlsl#L15)                                                      | P+V+VR|                  [Unmatched](#hlsl-pergeometry-isexphlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                             [package/Shaders/ISFullScreenVR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISFullScreenVR.hlsl#L15)                                             | P+V+VR|             [Unmatched](#hlsl-pergeometry-isfullscreenvrhlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                      [package/Shaders/ISHDR.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L29)                                                      | P+V+VR|                  [Unmatched](#hlsl-pergeometry-ishdrhlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                              [package/Shaders/ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L20)                                              | P+V+VR|              [Unmatched](#hlsl-pergeometry-isiblensflarehlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                        [package/Shaders/ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L29)                                        | P+V+VR|           [Unmatched](#hlsl-pergeometry-islightingcompositehlsl)          |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                 [package/Shaders/ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLocalMap.hlsl#L16)                                                 | P+V+VR|               [Unmatched](#hlsl-pergeometry-islocalmaphlsl)               |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                      [package/Shaders/ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISMap.hlsl#L15)                                                      | P+V+VR|                  [Unmatched](#hlsl-pergeometry-ismaphlsl)                 |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                    [package/Shaders/ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISNoise.hlsl#L43)                                                    | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isnoisehlsl)                |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRadialBlur.hlsl#L16)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-isradialblurhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L25)                                    | P+V+VR|         [Unmatched](#hlsl-pergeometry-isreflectionsraytracinghlsl)        |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISRefraction.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L19)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-isrefractionhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                  [package/Shaders/ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOBlur.hlsl#L16)                                                  | P+V+VR|                [Unmatched](#hlsl-pergeometry-issaoblurhlsl)               |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISSAOCameraZ.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOCameraZ.hlsl#L16)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-issaocamerazhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                             [package/Shaders/ISSAOComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L29)                                             | P+V+VR|             [Unmatched](#hlsl-pergeometry-issaocompositehlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                [package/Shaders/ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOMinify.hlsl#L16)                                                | P+V+VR|               [Unmatched](#hlsl-pergeometry-issaominifyhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                              [package/Shaders/ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L21)                                              | P+V+VR|              [Unmatched](#hlsl-pergeometry-issimplecolorhlsl)             |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                  [package/Shaders/ISSnowSSS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L21)                                                  | P+V+VR|                [Unmatched](#hlsl-pergeometry-issnowssshlsl)               |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                [package/Shaders/ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISUpsampleDynamicResolution.hlsl#L15)                                | P+V+VR|       [Unmatched](#hlsl-pergeometry-isupsampledynamicresolutionhlsl)      |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                       [package/Shaders/ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L17)                                       | P+V+VR|          [Unmatched](#hlsl-pergeometry-isvolumetriclightinghlsl)          |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                               [package/Shaders/ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L26)                                               | P+V+VR|              [Unmatched](#hlsl-pergeometry-iswaterblendhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                        [package/Shaders/ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L71)                                        | P+V+VR|           [Unmatched](#hlsl-pergeometry-iswaterdisplacementhlsl)          |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                [package/Shaders/ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterFlow.hlsl#L15)                                                | P+V+VR|               [Unmatched](#hlsl-pergeometry-iswaterflowhlsl)              |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                 [package/Shaders/ISWorldMap.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L18)                                                 | P+V+VR|               [Unmatched](#hlsl-pergeometry-isworldmaphlsl)               |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                  [package/Shaders/Lighting.hlsl:655](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L655)                                                  | P+V+VR|                [Unmatched](#hlsl-pergeometry-lightinghlsl)                |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                  [package/Shaders/Particle.hlsl:234](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L234)                                                  | P+V+VR|                [Unmatched](#hlsl-pergeometry-particlehlsl)                |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                       [package/Shaders/Sky.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L171)                                                       | P+V+VR|                   [Unmatched](#hlsl-pergeometry-skyhlsl)                  |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                   [package/Shaders/Utility.hlsl:329](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L329)                                                   | P+V+VR|                 [Unmatched](#hlsl-pergeometry-utilityhlsl)                |
|   b2   |                     |            `cbuffer`            |              PerGeometry             |                                                     [package/Shaders/Water.hlsl:365](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L365)                                                     | P+V+VR|                  [Unmatched](#hlsl-pergeometry-waterhlsl)                 |
|   b3   |   Light Limit Fix   |            `cbuffer`            |            StrictLightData           |             [features/Light Limit Fix/Shaders/LightLimitFix/LightLimitFix.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/LightLimitFix.hlsli#L7)             | P+V+VR|           [Unmatched](#hlsl-strictlightdata-lightlimitfixhlsli)           |
|   b4   |                     |            `cbuffer`            |               PerShader              |                                        [package/Shaders/Common/Permutation.hlsli:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Permutation.hlsli#L77)                                        | P+V+VR|              [`PerShader`](#hlsl-pershader-permutationhlsli)              |
|   b5   |   Grass Collision   |            `cbuffer`            |        GrassCollisionPerFrame        |            [features/Grass Collision/Shaders/GrassCollision/GrassCollision.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Grass%20Collision/Shaders/GrassCollision/GrassCollision.hlsli#L8)            | P+V+VR|[Mismatched (`PerFrame`)](#hlsl-grasscollisionperframe-grasscollisionhlsli)|
|   b5   |                     |            `cbuffer`            |              SharedData              |                                         [package/Shaders/Common/SharedData.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L11)                                         | P+V+VR|      [Mismatched (`SharedDataCB`)](#hlsl-shareddata-shareddatahlsli)      |
|   b6   |                     |            `cbuffer`            |              FeatureData             |                                        [package/Shaders/Common/SharedData.hlsli:186](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L186)                                        | P+V+VR|                                                                           |
|   b7   |                     |            `cbuffer`            |                  cb7                 |                                                  [package/Shaders/RunGrass.hlsl:128](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L128)                                                  | P+V+VR|                    [Unmatched](#hlsl-cb7-rungrasshlsl)                    |
|   b8   |                     |            `cbuffer`            |                  cb8                 |                                                  [package/Shaders/RunGrass.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L133)                                                  | P+V+VR|                    [Unmatched](#hlsl-cb8-rungrasshlsl)                    |
|   b9   |                     |            `cbuffer`            |          PreviousBonesBuffer         |                                             [package/Shaders/Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Skinned.hlsli#L4)                                             | P+V+VR|            [Unmatched](#hlsl-previousbonesbuffer-skinnedhlsli)            |
|   s0   |                     |          `SamplerState`         |             AlbedoSampler            |                                        [package/Shaders/ISLightingComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L11)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            DensitySampler            |                              [package/Shaders/ISVolumetricLightingRaymarchCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L2)                              | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             DepthSampler             |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L13)                                  | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             DepthSampler             |                                               [package/Shaders/ISSAOCameraZ.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOCameraZ.hlsl#L12)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             DepthSampler             |                                              [package/Shaders/ISSimpleColor.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L15)                                              | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             DepthSampler             |                                       [package/Shaders/ISVolumetricLighting.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L11)                                       | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |          DisplaceMapSampler          |                                        [package/Shaders/ISWaterDisplacement.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L53)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |         DisplaySamplerSampler        |                                        [package/Shaders/ISWaterDisplacement.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L55)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |      DownScaledBlurredHDRSampler     |                                              [package/Shaders/ISIBLensFlare.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L12)                                              | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            FlowmapSampler            |                                                [package/Shaders/ISWaterFlow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterFlow.hlsl#L11)                                                | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |          HeightMap01Sampler          |                                        [package/Shaders/ISWaterDisplacement.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L50)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           HeightMapSampler           |                                        [package/Shaders/ISWaterDisplacement.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L57)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                                     [package/Shaders/ISBlur.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L13)                                                     | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                                     [package/Shaders/ISCopy.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCopy.hlsl#L16)                                                     | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                             [package/Shaders/ISDepthOfField.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L12)                                             | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                             [package/Shaders/ISFullScreenVR.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISFullScreenVR.hlsl#L12)                                             | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                                      [package/Shaders/ISHDR.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L13)                                                      | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                                 [package/Shaders/ISLocalMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLocalMap.hlsl#L12)                                                 | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                               [package/Shaders/ISRadialBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRadialBlur.hlsl#L12)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             ImageSampler             |                                                 [package/Shaders/ISWorldMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L12)                                                 | P+V+VR|                                                                           |
|   s0   |   Dynamic Cubemaps  |          `SamplerState`         |             LinearSampler            |           [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L9)           | P+V+VR|                                                                           |
|   s0   |   Dynamic Cubemaps  |          `SamplerState`         |             LinearSampler            |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl#L13)         | P+V+VR|                                                                           |
|   s0   |         IBL         |          `SamplerState`         |             LinearSampler            |                                      [features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl#L14)                                      | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             LinearSampler            |                                        [package/Shaders/DeferredCompositeCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L25)                                        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            NoiseMapSampler           |                                                    [package/Shaders/ISNoise.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISNoise.hlsl#L39)                                                    | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             NormalSampler            |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L15)                                    | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            OriginalSampler           |                                                      [package/Shaders/ISExp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISExp.hlsl#L11)                                                      | P+V+VR|                                                                           |
|   s0   | Screen-Space Shadows|          `SamplerState`         |          PointBorderSampler          |        [features/Screen-Space Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen-Space%20Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L8)        | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           ReflectionSampler          |                                                     [package/Shaders/Water.hlsl:304](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L304)                                                     | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           SSRSourceSampler           |                                         [package/Shaders/ISApplyReflections.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L12)                                         | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            SampBaseSampler           |                                                    [package/Shaders/Effect.hlsl:408](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L408)                                                    | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            SampBaseSampler           |                                                  [package/Shaders/RunGrass.hlsl:354](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L354)                                                  | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            SampBaseSampler           |                                                       [package/Shaders/Sky.hlsl:163](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L163)                                                       | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            SampBaseSampler           |                                                   [package/Shaders/Utility.hlsl:296](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L296)                                                   | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            SampBloodColor            |                                              [package/Shaders/BloodSplatter.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L53)                                              | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           SampColorSampler           |                                                  [package/Shaders/Lighting.hlsl:446](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L446)                                                  | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |              SampDiffuse             |                                               [package/Shaders/DistantTree.hlsl:119](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L119)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           SampSourceTexture          |                                                  [package/Shaders/Particle.hlsl:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L216)                                                  | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           ShadowmapSampler           |                              [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L6)                              | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             SourceSampler            |                                                [package/Shaders/ISBasicCopy.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBasicCopy.hlsl#L11)                                                | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             SourceSampler            |                                               [package/Shaders/ISDownsample.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L13)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |              Src0Sampler             |                                             [package/Shaders/ISDoubleVision.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L12)                                             | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |              Src0Sampler             |                                                      [package/Shaders/ISMap.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISMap.hlsl#L11)                                                      | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |              Src0Sampler             |                                               [package/Shaders/ISRefraction.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L13)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |           TintMask0Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L11)                                               | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |            VLSourceSampler           |                     [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L12)                     | P+V+VR|                                                                           |
|   s0   |     Skylighting     |     `SamplerComparisonState`    |           comparisonSampler          |                     [features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl#L9)                     | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             depthSampler             |                                                  [package/Shaders/ISSnowSSS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L13)                                                  | P+V+VR|                                                                           |
|   s0   |   Dynamic Cubemaps  |          `SamplerState`         |          linear_wrap_sampler         |    [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L23)    | P+V+VR|                                                                           |
|   s0   |   Screen Space GI   |          `SamplerState`         |           samplerPointClamp          |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/common.hlsli:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/common.hlsli#L67)                   | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |         snowAlphaSpecSampler         |                                                [package/Shaders/ISDebugSnow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDebugSnow.hlsl#L11)                                                | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                                  [package/Shaders/ISSAOBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOBlur.hlsl#L12)                                                  | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                             [package/Shaders/ISSAOComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L13)                                             | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                                [package/Shaders/ISSAOMinify.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOMinify.hlsl#L12)                                                | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                             [package/Shaders/ISSILComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSILComposite.hlsl#L12)                                             | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                [package/Shaders/ISUpsampleDynamicResolution.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISUpsampleDynamicResolution.hlsl#L11)                                | P+V+VR|                                                                           |
|   s0   |                     |          `SamplerState`         |             sourceSampler            |                                               [package/Shaders/ISWaterBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L14)                                               | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             AdaptSampler             |                                                      [package/Shaders/ISHDR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L15)                                                      | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             AvgLumSampler            |                                                     [package/Shaders/ISBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L14)                                                     | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             BlendSampler             |                                                      [package/Shaders/ISHDR.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L17)                                                      | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |            BlurredSampler            |                                             [package/Shaders/ISDepthOfField.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L13)                                             | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             ColorSampler             |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L16)                                    | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             DepthSampler             |                                                 [package/Shaders/ISWorldMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L13)                                                 | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |            DiffuseSampler            |                                        [package/Shaders/ISLightingComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L12)                                        | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          HeightMap02Sampler          |                                        [package/Shaders/ISWaterDisplacement.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L51)                                        | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          IndLightingSampler          |                                             [package/Shaders/ISSILComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSILComposite.hlsl#L13)                                             | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |            LFSourceSampler           |                     [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L13)                     | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |         PreviousFrameSampler         |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L14)                                  | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |      PreviousFrameSourceSampler      |                                               [package/Shaders/ISDownsample.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L14)                                               | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             RampsSampler             |                                              [package/Shaders/ISIBLensFlare.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L13)                                              | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           RefractionSampler          |                                                     [package/Shaders/Water.hlsl:305](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L305)                                                     | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |              SAOSampler              |                                             [package/Shaders/ISSAOComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L14)                                             | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           SampBlendSampler           |                                                       [package/Shaders/Sky.hlsl:164](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L164)                                                       | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |            SampBloodAlpha            |                                              [package/Shaders/BloodSplatter.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L54)                                              | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |         SampGrayscaleTexture         |                                                  [package/Shaders/Particle.hlsl:218](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L218)                                                  | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           SampNormalSampler          |                                                    [package/Shaders/Effect.hlsl:409](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L409)                                                    | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           SampNormalSampler          |                                                   [package/Shaders/Utility.hlsl:297](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L297)                                                   | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |         SampShadowMaskSampler        |                                                  [package/Shaders/RunGrass.hlsl:355](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L355)                                                  | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |      SampTerrainParallaxSampler      |                                                  [package/Shaders/Lighting.hlsl:420](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L420)                                                  | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           ShadowMapSampler           |                                       [package/Shaders/ISVolumetricLighting.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L12)                                       | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          ShadowmapVLSampler          |                              [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L7)                              | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |              Src1Sampler             |                                             [package/Shaders/ISDoubleVision.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L13)                                             | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |              Src1Sampler             |                                               [package/Shaders/ISRefraction.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L14)                                               | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           TintMask1Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L12)                                               | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |           WaterMaskSampler           |                                         [package/Shaders/ISApplyReflections.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L13)                                         | P+V+VR|                                                                           |
|   s1   |   Screen Space GI   |          `SamplerState`         |          samplerLinearClamp          |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/common.hlsli:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/common.hlsli#L68)                   | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |             sceneSampler             |                                                [package/Shaders/ISDebugSnow.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDebugSnow.hlsl#L12)                                                | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          snowDiffuseSampler          |                                                  [package/Shaders/ISSnowSSS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L14)                                                  | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          uintStencilSampler          |                                              [package/Shaders/ISSimpleColor.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L16)                                              | P+V+VR|                                                                           |
|   s1   |                     |          `SamplerState`         |          waterHistorySampler         |                                               [package/Shaders/ISWaterBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L15)                                               | P+V+VR|                                                                           |
|   s10  |                     |          `SamplerState`         |         SSRReflectionSampler         |                                                     [package/Shaders/Water.hlsl:314](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L314)                                                     | P+V+VR|                                                                           |
|   s10  |                     |          `SamplerState`         |         SampProjDetailSampler        |                                                  [package/Shaders/Lighting.hlsl:483](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L483)                                                  | P+V+VR|                                                                           |
|   s10  |                     |          `SamplerState`         |           TintMask10Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L21)                                               | P+V+VR|                                                                           |
|   s11  |                     |          `SamplerState`         |        RawSSRReflectionSampler       |                                                     [package/Shaders/Water.hlsl:315](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L315)                                                     | P+V+VR|                                                                           |
|   s11  |                     |          `SamplerState`         |  SampCharacterLightProjNoiseSampler  |                                                  [package/Shaders/Lighting.hlsl:486](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L486)                                                  | P+V+VR|                                                                           |
|   s11  |                     |          `SamplerState`         |           TintMask11Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L22)                                               | P+V+VR|                                                                           |
|   s12  |                     |          `SamplerState`         |SampRimSoftLightWorldMapOverlaySampler|                                                  [package/Shaders/Lighting.hlsl:487](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L487)                                                  | P+V+VR|                                                                           |
|   s12  |                     |          `SamplerState`         |           TintMask12Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L23)                                               | P+V+VR|                                                                           |
|   s13  |                     |          `SamplerState`         |       SampLandLodBlend1Sampler       |                                                  [package/Shaders/Lighting.hlsl:496](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L496)                                                  | P+V+VR|                                                                           |
|   s13  |                     |          `SamplerState`         |    SampWorldMapOverlaySnowSampler    |                                                  [package/Shaders/Lighting.hlsl:490](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L490)                                                  | P+V+VR|                                                                           |
|   s13  |                     |          `SamplerState`         |           TintMask13Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L24)                                               | P+V+VR|                                                                           |
|   s14  |                     |          `SamplerState`         |         SampShadowMaskSampler        |                                                  [package/Shaders/Lighting.hlsl:502](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L502)                                                  | P+V+VR|                                                                           |
|   s14  |                     |          `SamplerState`         |           TintMask14Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L25)                                               | P+V+VR|                                                                           |
|   s15  |                     |          `SamplerState`         |       SampLandLodBlend2Sampler       |                                                  [package/Shaders/Lighting.hlsl:497](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L497)                                                  | P+V+VR|                                                                           |
|   s15  |                     |          `SamplerState`         |        SampLandLodNoiseSampler       |                                                  [package/Shaders/Lighting.hlsl:499](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L499)                                                  | P+V+VR|                                                                           |
|   s15  |                     |          `SamplerState`         |           TintMask15Sampler          |                                               [package/Shaders/ISAlphaBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L26)                                               | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |              AvgSampler              |                                                      [package/Shaders/ISHDR.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L19)                                                      | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |             DepthSampler             |                                             [package/Shaders/ISDepthOfField.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L14)                                             | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |             DepthSampler             |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L17)                                    | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |          DisplacementSampler         |                                                     [package/Shaders/Water.hlsl:306](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L306)                                                     | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |       InverseRepartitionSampler      |                              [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L8)                              | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |           MainBufferSampler          |                                         [package/Shaders/ISApplyReflections.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L14)                                         | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |             MasksSampler             |                                              [package/Shaders/ISIBLensFlare.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L14)                                              | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |         MotionVectorsSampler         |                                               [package/Shaders/ISDownsample.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L15)                                               | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |           SampDepthSampler           |                                                   [package/Shaders/Utility.hlsl:298](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L298)                                                   | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |            SampFlareColor            |                                              [package/Shaders/BloodSplatter.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L55)                                              | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |         SampNoiseGradSampler         |                                                       [package/Shaders/Sky.hlsl:165](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L165)                                                       | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |           SampNoiseSampler           |                                                    [package/Shaders/Effect.hlsl:410](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L410)                                                    | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |           SampNormalSampler          |                                                  [package/Shaders/RunGrass.hlsl:359](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L359)                                                  | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |   SampPrecipitationOcclusionTexture  |                                                  [package/Shaders/Particle.hlsl:221](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L221)                                                  | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |          SampSpecularSampler         |                                                  [package/Shaders/Lighting.hlsl:451](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L451)                                                  | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |            SpecularSampler           |                                        [package/Shaders/ISLightingComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L13)                                        | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |           TintMask2Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L13)                                               | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |               VLSampler              |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L15)                                  | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |             depthSampler             |                                             [package/Shaders/ISSAOComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L15)                                             | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |          motionBufferSampler         |                                               [package/Shaders/ISWaterBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L16)                                               | P+V+VR|                                                                           |
|   s2   |                     |          `SamplerState`         |         snowAlphaSpecSampler         |                                                  [package/Shaders/ISSnowSSS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L15)                                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |             AlphaSampler             |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L18)                                    | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |            AvgDepthSampler           |                                             [package/Shaders/ISDepthOfField.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L15)                                             | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |            CubeMapSampler            |                                                     [package/Shaders/Water.hlsl:307](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L307)                                                     | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |             NoiseSampler             |                              [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L9)                              | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |         NormalsSSRMaskSampler        |                                             [package/Shaders/ISSAOComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L16)                                             | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |          RepartitionSampler          |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L16)                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |              SAOSampler              |                                        [package/Shaders/ISLightingComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L14)                                        | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |           SampDepthSampler           |                                                    [package/Shaders/Effect.hlsl:411](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L411)                                                    | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |             SampFlareHDR             |                                              [package/Shaders/BloodSplatter.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L56)                                              | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |        SampProjDiffuseSampler        |                                                  [package/Shaders/Lighting.hlsl:459](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L459)                                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |           SampRMAOSSampler           |                                                  [package/Shaders/RunGrass.hlsl:360](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L360)                                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |         SampShadowMapSampler         |                                                   [package/Shaders/Utility.hlsl:299](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L299)                                                   | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |            SampTintSampler           |                                                  [package/Shaders/Lighting.hlsl:454](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L454)                                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |          SampUnderwaterMask          |                                                  [package/Shaders/Particle.hlsl:222](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L222)                                                  | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |           TintMask3Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L14)                                               | P+V+VR|                                                                           |
|   s3   |                     |          `SamplerState`         |          depthBufferSampler          |                                               [package/Shaders/ISWaterBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L17)                                               | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |              FogSampler              |                                        [package/Shaders/ISLightingComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L15)                                        | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |              MaskSampler             |                                             [package/Shaders/ISDepthOfField.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L16)                                             | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |        NoiseGradSamplerSampler       |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L17)                                  | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |           Normals01Sampler           |                                                     [package/Shaders/Water.hlsl:308](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L308)                                                     | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |           SampDetailSampler          |                                                  [package/Shaders/Lighting.hlsl:455](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L455)                                                  | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |            SampEnvSampler            |                                                  [package/Shaders/Lighting.hlsl:463](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L463)                                                  | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |         SampGrayscaleSampler         |                                                    [package/Shaders/Effect.hlsl:412](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L412)                                                    | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |          SampParallaxSampler         |                                                  [package/Shaders/Lighting.hlsl:468](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L468)                                                  | P+V+VR|                                                                           |
|   s4   |                     |     `SamplerComparisonState`    |       SampShadowMapSamplerComp       |                                                   [package/Shaders/Utility.hlsl:300](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L300)                                                   | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |         SampSubsurfaceSampler        |                                                  [package/Shaders/RunGrass.hlsl:361](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L361)                                                  | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |           TintMask4Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L15)                                               | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |         snowSpecAlphaSampler         |                                             [package/Shaders/ISSAOComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L17)                                             | P+V+VR|                                                                           |
|   s4   |                     |          `SamplerState`         |           waterMaskSampler           |                                               [package/Shaders/ISWaterBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L18)                                               | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |           DirDiffuseSampler          |                                        [package/Shaders/ISLightingComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L16)                                        | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |         MotionVectorsSampler         |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L18)                                  | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |           Normals02Sampler           |                                                     [package/Shaders/Water.hlsl:309](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L309)                                                     | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |          SampEnvMaskSampler          |                                                  [package/Shaders/Lighting.hlsl:464](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L464)                                                  | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |           SampRMAOSSampler           |                                                  [package/Shaders/Lighting.hlsl:469](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L469)                                                  | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |          SampStencilSampler          |                                                   [package/Shaders/Utility.hlsl:301](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L301)                                                   | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |           TintMask5Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L16)                                               | P+V+VR|                                                                           |
|   s5   |                     |          `SamplerState`         |           shadowMaskSampler          |                                             [package/Shaders/ISSAOComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L18)                                             | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |          DirSpecularSampler          |                                        [package/Shaders/ISLightingComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L17)                                        | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |           Normals03Sampler           |                                                     [package/Shaders/Water.hlsl:310](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L310)                                                     | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |         PreviousDepthSampler         |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L19)                                  | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |           SSRSourceSampler           |                                             [package/Shaders/ISSAOComposite.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L19)                                             | P+V+VR|                                                                           |
|   s6   |                     |     `SamplerComparisonState`    |     SampFocusShadowMapSamplerComp    |                                                   [package/Shaders/Utility.hlsl:302](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L302)                                                   | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |            SampGlowSampler           |                                                  [package/Shaders/Lighting.hlsl:472](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L472)                                                  | P+V+VR|                                                                           |
|   s6   |                     |          `SamplerState`         |           TintMask6Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L17)                                               | P+V+VR|                                                                           |
|   s7   |                     |          `SamplerState`         |             DepthSampler             |                                                     [package/Shaders/Water.hlsl:311](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L311)                                                     | P+V+VR|                                                                           |
|   s7   |                     |          `SamplerState`         |         SampGrayscaleSampler         |                                                   [package/Shaders/Utility.hlsl:303](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L303)                                                   | P+V+VR|                                                                           |
|   s7   |                     |          `SamplerState`         |           ShadowMaskSampler          |                                        [package/Shaders/ISLightingComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L18)                                        | P+V+VR|                                                                           |
|   s7   |                     |          `SamplerState`         |           TintMask7Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L18)                                               | P+V+VR|                                                                           |
|   s8   |                     |          `SamplerState`         |            FlowMapSampler            |                                                     [package/Shaders/Water.hlsl:312](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L312)                                                     | P+V+VR|                                                                           |
|   s8   |                     |          `SamplerState`         |           SampLayerSampler           |                                                  [package/Shaders/Lighting.hlsl:475](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L475)                                                  | P+V+VR|                                                                           |
|   s8   |                     |          `SamplerState`         |         SampProjNormalSampler        |                                                  [package/Shaders/Lighting.hlsl:477](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L477)                                                  | P+V+VR|                                                                           |
|   s8   |                     |          `SamplerState`         |           TintMask8Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L19)                                               | P+V+VR|                                                                           |
|   s9   |                     |          `SamplerState`         |         FlowMapNormalsSampler        |                                                     [package/Shaders/Water.hlsl:313](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L313)                                                     | P+V+VR|                                                                           |
|   s9   |                     |          `SamplerState`         |         SampBackLightSampler         |                                                  [package/Shaders/Lighting.hlsl:480](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L480)                                                  | P+V+VR|                                                                           |
|   s9   |                     |          `SamplerState`         |           TintMask9Sampler           |                                               [package/Shaders/ISAlphaBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L20)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               AlbedoTex              |                                        [package/Shaders/ISLightingComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L20)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float3>`       |             AlbedoTexture            |                                          [package/Shaders/AmbientCompositeCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L9)                                          | P+V+VR|                                                                           |
|   t0   |Subsurface Scattering|       `Texture2D<float4>`       |             ColorTexture             | [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L3) | P+V+VR|                                                                           |
|   t0   |                     |       `Texture3D<float4>`       |              DensityTex              |                              [package/Shaders/ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L4)                              | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               DepthTex               |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L21)                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               DepthTex               |                                               [package/Shaders/ISSAOCameraZ.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOCameraZ.hlsl#L14)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               DepthTex               |                                              [package/Shaders/ISSimpleColor.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L18)                                              | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               DepthTex               |                                       [package/Shaders/ISVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L14)                                       | P+V+VR|                                                                           |
|   t0   |   Dynamic Cubemaps  |        `Texture2D<float>`       |             DepthTexture             |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl#L10)         | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            DisplaceMapTex            |                                        [package/Shaders/ISWaterDisplacement.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L64)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |           DisplaySamplerTex          |                                        [package/Shaders/ISWaterDisplacement.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L66)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |        DownScaledBlurredHDRTex       |                                              [package/Shaders/ISIBLensFlare.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L16)                                              | P+V+VR|                                                                           |
|   t0   |   Dynamic Cubemaps  |      `TextureCube<float4>`      |           EnvCaptureTexture          |           [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L3)           | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |              FlowmapTex              |                                                [package/Shaders/ISWaterFlow.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterFlow.hlsl#L13)                                                | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            HeightMap01Tex            |                                        [package/Shaders/ISWaterDisplacement.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L61)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |             HeightMapTex             |                                        [package/Shaders/ISWaterDisplacement.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L68)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                                     [package/Shaders/ISBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L16)                                                     | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                                     [package/Shaders/ISCopy.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCopy.hlsl#L18)                                                     | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                             [package/Shaders/ISDepthOfField.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L18)                                             | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                             [package/Shaders/ISFullScreenVR.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISFullScreenVR.hlsl#L13)                                             | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                                      [package/Shaders/ISHDR.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L21)                                                      | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                                 [package/Shaders/ISLocalMap.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLocalMap.hlsl#L14)                                                 | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                               [package/Shaders/ISRadialBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRadialBlur.hlsl#L14)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               ImageTex               |                                                 [package/Shaders/ISWorldMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L15)                                                 | P+V+VR|                                                                           |
|   t0   |   Frame Generation  |        `Texture2D<float>`       |             InputTexture             |[features/Frame Generation/Shaders/FrameGeneration/CopyDepthToSharedBufferCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Frame%20Generation/Shaders/FrameGeneration/CopyDepthToSharedBufferCS.hlsl#L1)| P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |              NoiseMapTex             |                                                    [package/Shaders/ISNoise.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISNoise.hlsl#L41)                                                    | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               NormalTex              |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L20)                                    | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |              OriginalTex             |                                                      [package/Shaders/ISExp.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISExp.hlsl#L13)                                                      | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |             ReflectionTex            |                                                     [package/Shaders/Water.hlsl:317](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L317)                                                     | P+V+VR|                                                                           |
|   t0   |         IBL         |      `TextureCube<float4>`      |           ReflectionTexture          |                                       [features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl#L6)                                       | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |             SSRSourceTex             |                                         [package/Shaders/ISApplyReflections.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L16)                                         | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float3>`       |                Source                |                                        [package/Shaders/Upscaling/RCAS/RCAS.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Upscaling/RCAS/RCAS.hlsl#L37)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               SourceTex              |                                                [package/Shaders/ISBasicCopy.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBasicCopy.hlsl#L13)                                                | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               SourceTex              |                                               [package/Shaders/ISDownsample.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L17)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float3>`       |            SpecularTexture           |                                        [package/Shaders/DeferredCompositeCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L10)                                        | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |                Src0Tex               |                                             [package/Shaders/ISDoubleVision.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L15)                                             | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |                Src0Tex               |                                                      [package/Shaders/ISMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISMap.hlsl#L13)                                                      | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |                Src0Tex               |                                               [package/Shaders/ISRefraction.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L16)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float2>`       |                TAAMask               |                                  [package/Shaders/Upscaling/EncodeTexturesCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Upscaling/EncodeTexturesCS.hlsl#L1)                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            TexBaseSampler            |                                                    [package/Shaders/Effect.hlsl:414](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L414)                                                    | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            TexBaseSampler            |                                                  [package/Shaders/RunGrass.hlsl:365](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L365)                                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            TexBaseSampler            |                                                       [package/Shaders/Sky.hlsl:167](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L167)                                                       | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            TexBaseSampler            |                                                   [package/Shaders/Utility.hlsl:305](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L305)                                                   | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |             TexBloodColor            |                                              [package/Shaders/BloodSplatter.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L58)                                              | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |            TexColorSampler           |                                                  [package/Shaders/Lighting.hlsl:546](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L546)                                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |              TexDiffuse              |                                               [package/Shaders/DistantTree.hlsl:121](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L121)                                               | P+V+VR|                                                                           |
|   t0   |   Terrain Shadows   |        `Texture2D<float>`       |               TexHeight              |            [features/Terrain Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L1)            | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |           TexSourceTexture           |                                                  [package/Shaders/Particle.hlsl:225](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L225)                                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |             TintMask0Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L28)                                               | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |              VLSourceTex             |                     [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L15)                     | P+V+VR|                                                                           |
|   t0   |   Light Limit Fix   | `StructuredBuffer<ClusterAABB>` |               clusters               |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L11)          | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               depthTex               |                                                  [package/Shaders/ISSnowSSS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L17)                                                  | P+V+VR|                                                                           |
|   t0   |   Dynamic Cubemaps  |          `TextureCube`          |             inputTexture             |    [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L20)    | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |           snowAlphaSpecTex           |                                                [package/Shaders/ISDebugSnow.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDebugSnow.hlsl#L14)                                                | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                                  [package/Shaders/ISSAOBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOBlur.hlsl#L14)                                                  | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                             [package/Shaders/ISSAOComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L21)                                             | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                                [package/Shaders/ISSAOMinify.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOMinify.hlsl#L14)                                                | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                             [package/Shaders/ISSILComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSILComposite.hlsl#L15)                                             | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                [package/Shaders/ISUpsampleDynamicResolution.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISUpsampleDynamicResolution.hlsl#L13)                                | P+V+VR|                                                                           |
|   t0   |                     |       `Texture2D<float4>`       |               sourceTex              |                                               [package/Shaders/ISWaterBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L20)                                               | P+V+VR|                                                                           |
|   t0   |   Screen Space GI   |        `Texture2D<half>`        |               srcDepth               |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L12)                   | P+V+VR|                                                                           |
|   t0   |   Screen Space GI   |        `Texture2D<half>`        |               srcDepth               |                [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L6)                | P+V+VR|                                                                           |
|   t0   |   Screen Space GI   |        `Texture2D<half4>`       |              srcDiffuse              |          [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L7)          | P+V+VR|                                                                           |
|   t0   |   Screen Space GI   |        `Texture2D<float>`       |              srcNDCDepth             |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L18)        | P+V+VR|                                                                           |
|   t0   |   Screen Space GI   |        `Texture2D<float>`       |            srcWorkingDepth           |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L39)                     | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               AdaptTex               |                                                      [package/Shaders/ISHDR.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L23)                                                      | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               AvgLumTex              |                                                     [package/Shaders/ISBlur.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L17)                                                     | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               BlendTex               |                                                      [package/Shaders/ISHDR.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L25)                                                      | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |              BlurredTex              |                                             [package/Shaders/ISDepthOfField.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L19)                                             | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               ColorTex               |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L21)                                    | P+V+VR|                                                                           |
|   t1   |   Dynamic Cubemaps  |       `Texture2D<float4>`       |             ColorTexture             |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl#L11)         | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               DepthTex               |                                                 [package/Shaders/ISWorldMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L16)                                                 | P+V+VR|                                                                           |
|   t1   |Subsurface Scattering|       `Texture2D<float4>`       |             DepthTexture             | [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L4) | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |              DiffuseTex              |                                        [package/Shaders/ISLightingComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L21)                                        | P+V+VR|                                                                           |
|   t1   |         IBL         |      `TextureCube<float3>`      |              EnvTexture              |                                      [features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl#L10)                                      | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |            HeightMap02Tex            |                                        [package/Shaders/ISWaterDisplacement.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L62)                                        | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |            IndLightingTex            |                                             [package/Shaders/ISSILComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSILComposite.hlsl#L16)                                             | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |              LFSourceTex             |                     [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L16)                     | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float3>`       |        NormalRoughnessTexture        |                                         [package/Shaders/AmbientCompositeCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L10)                                         | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |        PreviousFrameSourceTex        |                                               [package/Shaders/ISDownsample.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L18)                                               | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |           PreviousFrameTex           |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L22)                                  | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |               RampsTex               |                                              [package/Shaders/ISIBLensFlare.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L17)                                              | P+V+VR|                                                                           |
|   t1   |   Dynamic Cubemaps  |      `TextureCube<float4>`      |          ReflectionsTexture          |           [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L4)           | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |             RefractionTex            |                                                     [package/Shaders/Water.hlsl:318](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L318)                                                     | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |                SAOTex                |                                             [package/Shaders/ISSAOComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L22)                                             | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |             ShadowMapTex             |                                       [package/Shaders/ISVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L15)                                       | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |                Src1Tex               |                                             [package/Shaders/ISDoubleVision.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L16)                                             | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |                Src1Tex               |                                               [package/Shaders/ISRefraction.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L17)                                               | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |            TexBlendSampler           |                                                       [package/Shaders/Sky.hlsl:168](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L168)                                                       | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |             TexBloodAlpha            |                                              [package/Shaders/BloodSplatter.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L59)                                              | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |          TexGrayscaleTexture         |                                                  [package/Shaders/Particle.hlsl:227](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L227)                                                  | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |         TexLandColor2Sampler         |                                                  [package/Shaders/Lighting.hlsl:507](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L507)                                                  | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |           TexNormalSampler           |                                                    [package/Shaders/Effect.hlsl:415](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L415)                                                    | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |           TexNormalSampler           |                                                  [package/Shaders/Lighting.hlsl:547](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L547)                                                  | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |           TexNormalSampler           |                                                   [package/Shaders/Utility.hlsl:306](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L306)                                                   | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |         TexShadowMaskSampler         |                                                  [package/Shaders/RunGrass.hlsl:366](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L366)                                                  | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |             TintMask1Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L29)                                               | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |             WaterMaskTex             |                                         [package/Shaders/ISApplyReflections.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L17)                                         | P+V+VR|                                                                           |
|   t1   |   Light Limit Fix   |    `StructuredBuffer<Light>`    |                lights                |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L12)          | P+V+VR|                    [Unmatched](#hlsl-light-commonhlsli)                   |
|   t1   |                     |       `Texture2D<float4>`       |               sceneTex               |                                                [package/Shaders/ISDebugSnow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDebugSnow.hlsl#L15)                                                | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |            snowDiffuseTex            |                                                  [package/Shaders/ISSnowSSS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L18)                                                  | P+V+VR|                                                                           |
|   t1   |   Screen Space GI   |        `Texture2D<half>`        |                 srcAo                |                [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L7)                | P+V+VR|                                                                           |
|   t1   |   Screen Space GI   |        `Texture2D<half>`        |             srcCurrDepth             |          [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L8)          | P+V+VR|                                                                           |
|   t1   |   Screen Space GI   |        `Texture2D<half4>`       |          srcNormalRoughness          |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L13)                   | P+V+VR|                                                                           |
|   t1   |   Screen Space GI   |       `Texture2D<float4>`       |          srcNormalRoughness          |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L40)                     | P+V+VR|                                                                           |
|   t1   |                     |        `Texture2D<uint4>`       |            uintStencilTex            |                                              [package/Shaders/ISSimpleColor.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L19)                                              | P+V+VR|                                                                           |
|   t1   |                     |       `Texture2D<float4>`       |            waterHistoryTex           |                                               [package/Shaders/ISWaterBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L21)                                               | P+V+VR|                                                                           |
|   t10  |                     |       `Texture2D<float4>`       |           SSRReflectionTex           |                                                     [package/Shaders/Water.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L327)                                                     | P+V+VR|                                                                           |
|   t10  |                     |       `Texture2D<float4>`       |             SsgiAoTexture            |                                        [package/Shaders/DeferredCompositeCS.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L37)                                        | P+V+VR|                                                                           |
|   t10  |                     |       `Texture2D<float4>`       |         TexLandNormal4Sampler        |                                                  [package/Shaders/Lighting.hlsl:515](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L515)                                                  | P+V+VR|                                                                           |
|   t10  |                     |       `Texture2D<float4>`       |             TexProjDetail            |                                                  [package/Shaders/Lighting.hlsl:582](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L582)                                                  | P+V+VR|                                                                           |
|   t10  |                     |       `Texture2D<float4>`       |             TintMask10Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L38)                                               | P+V+VR|                                                                           |
|   t10  |   Screen Space GI   |        `Texture2D<half4>`       |           srcPrevGISpecular          |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L17)         | P+V+VR|                                                                           |
|   t11  |                     |       `Texture2D<float4>`       |          RawSSRReflectionTex         |                                                     [package/Shaders/Water.hlsl:328](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L328)                                                     | P+V+VR|                                                                           |
|   t11  |                     |       `Texture2D<float4>`       |             SsgiYTexture             |                                        [package/Shaders/DeferredCompositeCS.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L38)                                        | P+V+VR|                                                                           |
|   t11  |                     |       `Texture2D<float4>`       |   TexCharacterLightProjNoiseSampler  |                                                  [package/Shaders/Lighting.hlsl:585](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L585)                                                  | P+V+VR|                                                                           |
|   t11  |                     |       `Texture2D<float4>`       |         TexLandNormal5Sampler        |                                                  [package/Shaders/Lighting.hlsl:516](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L516)                                                  | P+V+VR|                                                                           |
|   t11  |                     |       `Texture2D<float4>`       |             TintMask11Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L39)                                               | P+V+VR|                                                                           |
|   t12  |                     |       `Texture2D<float4>`       |            SsgiCoCgTexture           |                                        [package/Shaders/DeferredCompositeCS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L39)                                        | P+V+VR|                                                                           |
|   t12  |                     |       `Texture2D<float4>`       |         TexLandNormal6Sampler        |                                                  [package/Shaders/Lighting.hlsl:517](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L517)                                                  | P+V+VR|                                                                           |
|   t12  |                     |       `Texture2D<float4>`       | TexRimSoftLightWorldMapOverlaySampler|                                                  [package/Shaders/Lighting.hlsl:586](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L586)                                                  | P+V+VR|                                                                           |
|   t12  |                     |       `Texture2D<float4>`       |             TintMask12Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L40)                                               | P+V+VR|                                                                           |
|   t13  |                     |       `Texture2D<float4>`       |          SsgiSpecularTexture         |                                        [package/Shaders/DeferredCompositeCS.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L40)                                        | P+V+VR|                                                                           |
|   t13  |                     |       `Texture2D<float4>`       |        TexLandLodBlend1Sampler       |                                                  [package/Shaders/Lighting.hlsl:595](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L595)                                                  | P+V+VR|                                                                           |
|   t13  |                     |       `Texture2D<float4>`       |     TexWorldMapOverlaySnowSampler    |                                                  [package/Shaders/Lighting.hlsl:589](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L589)                                                  | P+V+VR|                                                                           |
|   t13  |                     |       `Texture2D<float4>`       |             TintMask13Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L41)                                               | P+V+VR|                                                                           |
|   t14  |                     |       `Texture2D<float4>`       |         TexShadowMaskSampler         |                                                  [package/Shaders/Lighting.hlsl:601](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L601)                                                  | P+V+VR|                                                                           |
|   t14  |                     |       `Texture2D<float4>`       |             TintMask14Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L42)                                               | P+V+VR|                                                                           |
|   t15  |                     |       `Texture2D<float4>`       |        TexLandLodBlend2Sampler       |                                                  [package/Shaders/Lighting.hlsl:596](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L596)                                                  | P+V+VR|                                                                           |
|   t15  |                     |       `Texture2D<float4>`       |        TexLandLodNoiseSampler        |                                                  [package/Shaders/Lighting.hlsl:598](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L598)                                                  | P+V+VR|                                                                           |
|   t15  |                     |       `Texture2D<float4>`       |             TintMask15Tex            |                                               [package/Shaders/ISAlphaBlend.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L43)                                               | P+V+VR|                                                                           |
|   t17  |                     |       `Texture2D<float4>`       |             DepthTexture             |                                        [package/Shaders/Common/SharedData.hlsli:202](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L202)                                        | P+V+VR|                                                                           |
|   t17  |                     |        `Texture2D<float>`       |            TexDepthSampler           |                                                       [package/Shaders/Sky.hlsl:190](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L190)                                                       | P+V+VR|                                                                           |
|   t19  |                     |  `StructuredBuffer<ShadowData>` |           SharedShadowData           |                                     [package/Shaders/Common/ShadowSampling.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/ShadowSampling.hlsli#L30)                                     | P+V+VR|             [Unmatched](#hlsl-shadowdata-shadowsamplinghlsli)             |
|   t2   |                     |       `Texture2D<float4>`       |                AvgTex                |                                                      [package/Shaders/ISHDR.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L27)                                                      | P+V+VR|                                                                           |
|   t2   |   Dynamic Cubemaps  |      `TextureCube<float4>`      |            DefaultCubemap            |           [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L5)           | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |               DepthTex               |                                             [package/Shaders/ISDepthOfField.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L20)                                             | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |               DepthTex               |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L22)                                    | P+V+VR|                                                                           |
|   t2   |                     |        `Texture2D<float>`       |             DepthTexture             |                                         [package/Shaders/AmbientCompositeCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L11)                                         | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |            DisplacementTex           |                                                     [package/Shaders/Water.hlsl:319](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L319)                                                     | P+V+VR|                                                                           |
|   t2   |         IBL         |      `TextureCube<float3>`      |         EnvReflectionsTexture        |                                      [features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl#L11)                                      | P+V+VR|                                                                           |
|   t2   |                     |       `Texture1D<float4>`       |         InverseRepartitionTex        |                             [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L13)                             | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |             MainBufferTex            |                                         [package/Shaders/ISApplyReflections.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L18)                                         | P+V+VR|                                                                           |
|   t2   |Subsurface Scattering|       `Texture2D<float4>`       |              MaskTexture             | [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L5) | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |               MasksTex               |                                              [package/Shaders/ISIBLensFlare.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L18)                                              | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |           MotionVectorsTex           |                                               [package/Shaders/ISDownsample.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L19)                                               | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |              SpecularTex             |                                        [package/Shaders/ISLightingComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L22)                                        | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |        TexDepthUtilitySampler        |                                                   [package/Shaders/Utility.hlsl:307](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L307)                                                   | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |             TexFlareColor            |                                              [package/Shaders/BloodSplatter.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L60)                                              | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |         TexLandColor3Sampler         |                                                  [package/Shaders/Lighting.hlsl:508](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L508)                                                  | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |          TexNoiseGradSampler         |                                                       [package/Shaders/Sky.hlsl:169](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L169)                                                       | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |            TexNoiseSampler           |                                                    [package/Shaders/Effect.hlsl:416](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L416)                                                    | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |           TexNormalSampler           |                                                  [package/Shaders/RunGrass.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L377)                                                  | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |   TexPrecipitationOcclusionTexture   |                                                  [package/Shaders/Particle.hlsl:230](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L230)                                                  | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |          TexSpecularSampler          |                                                  [package/Shaders/Lighting.hlsl:550](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L550)                                                  | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |             TintMask2Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L30)                                               | P+V+VR|                                                                           |
|   t2   |                     |       `Texture3D<float4>`       |                 VLTex                |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L23)                                  | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |               depthTex               |                                             [package/Shaders/ISSAOComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L23)                                             | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |            motionBufferTex           |                                               [package/Shaders/ISWaterBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L22)                                               | P+V+VR|                                                                           |
|   t2   |                     |       `Texture2D<float4>`       |           snowAlphaSpecTex           |                                                  [package/Shaders/ISSnowSSS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L19)                                                  | P+V+VR|                                                                           |
|   t2   |   Screen Space GI   |        `Texture2D<half4>`       |             srcCurrNormal            |          [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L9)          | P+V+VR|                                                                           |
|   t2   |   Screen Space GI   |        `Texture2D<half4>`       |                srcIlY                |                [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L8)                | P+V+VR|                                                                           |
|   t2   |   Screen Space GI   |       `Texture2D<float3>`       |              srcRadiance             |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L41)                     | P+V+VR|                                                                           |
|   t20  |                     |       `Texture2D<float4>`       |           Glint2023NoiseMap          |                                   [package/Shaders/Common/Glints/Glints2023.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Glints/Glints2023.hlsli#L7)                                   | P+V+VR|                                                                           |
|   t25  |    Cloud Shadows    |       `TextureCube<float>`      |          CloudShadowsTexture         |                  [features/Cloud Shadows/Shaders/CloudShadows/CloudShadows.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Cloud%20Shadows/Shaders/CloudShadows/CloudShadows.hlsli#L3)                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |               AlphaTex               |                                    [package/Shaders/ISReflectionsRayTracing.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L23)                                    | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |              AvgDepthTex             |                                             [package/Shaders/ISDepthOfField.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L21)                                             | P+V+VR|                                                                           |
|   t3   |                     |      `TextureCube<float4>`      |              CubeMapTex              |                                                     [package/Shaders/Water.hlsl:320](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L320)                                                     | P+V+VR|                                                                           |
|   t3   |                     |       `Texture3D<float4>`       |               NoiseTex               |                             [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L14)                             | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |           NormalsSSRMaskTex          |                                             [package/Shaders/ISSAOComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L24)                                             | P+V+VR|                                                                           |
|   t3   |                     |       `Texture1D<float4>`       |            RepartitionTex            |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L24)                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |                SAOTex                |                                        [package/Shaders/ISLightingComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L23)                                        | P+V+VR|                                                                           |
|   t3   |                     |         `Texture3D<sh2>`        |         SkylightingProbeArray        |                                         [package/Shaders/AmbientCompositeCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L16)                                         | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |         TexDepthSamplerEffect        |                                                    [package/Shaders/Effect.hlsl:417](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L417)                                                    | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |              TexFlareHDR             |                                              [package/Shaders/BloodSplatter.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L61)                                              | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |         TexLandColor4Sampler         |                                                  [package/Shaders/Lighting.hlsl:509](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L509)                                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |         TexProjDiffuseSampler        |                                                  [package/Shaders/Lighting.hlsl:558](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L558)                                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |            TexRMAOSSampler           |                                                  [package/Shaders/RunGrass.hlsl:378](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L378)                                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |            TexTintSampler            |                                                  [package/Shaders/Lighting.hlsl:553](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L553)                                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |           TexUnderwaterMask          |                                                  [package/Shaders/Particle.hlsl:231](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L231)                                                  | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |             TintMask3Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L31)                                               | P+V+VR|                                                                           |
|   t3   |                     |       `Texture2D<float4>`       |            depthBufferTex            |                                               [package/Shaders/ISWaterBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L23)                                               | P+V+VR|                                                                           |
|   t3   |   Screen Space GI   |        `Texture2D<half2>`       |               srcIlCoCg              |                [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L9)                | P+V+VR|                                                                           |
|   t3   |   Screen Space GI   |       `Texture2D<float4>`       |                srcIlY                |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L15)                   | P+V+VR|                                                                           |
|   t3   |   Screen Space GI   |        `Texture2D<half3>`       |              srcPrevGeo              |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L10)         | P+V+VR|                                                                           |
|   t30  |   Dynamic Cubemaps  |      `TextureCube<float4>`      |         EnvReflectionsTexture        |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L8)         | P+V+VR|                                                                           |
|   t31  |   Dynamic Cubemaps  |      `TextureCube<float4>`      |              EnvTexture              |         [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L9)         | P+V+VR|                                                                           |
|   t35  |   Light Limit Fix   |    `StructuredBuffer<Light>`    |                lights                |            [features/Light Limit Fix/Shaders/LightLimitFix/LightLimitFix.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/LightLimitFix.hlsli#L14)            | P+V+VR|                                                                           |
|   t36  |   Light Limit Fix   |     `StructuredBuffer<uint>`    |               lightList              |            [features/Light Limit Fix/Shaders/LightLimitFix/LightLimitFix.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/LightLimitFix.hlsli#L15)            | P+V+VR|                                                                           |
|   t37  |   Light Limit Fix   |  `StructuredBuffer<LightGrid>`  |               lightGrid              |            [features/Light Limit Fix/Shaders/LightLimitFix/LightLimitFix.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/LightLimitFix.hlsli#L16)            | P+V+VR|                                                                           |
|   t4   |                     |        `Texture2D<float>`       |             DepthTexture             |                                        [package/Shaders/DeferredCompositeCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L18)                                        | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |                FogTex                |                                        [package/Shaders/ISLightingComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L24)                                        | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |                MaskTex               |                                             [package/Shaders/ISDepthOfField.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L22)                                             | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |          NoiseGradSamplerTex         |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L25)                                  | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |             Normals01Tex             |                                                     [package/Shaders/Water.hlsl:321](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L321)                                                     | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |           TexDetailSampler           |                                                  [package/Shaders/Lighting.hlsl:554](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L554)                                                  | P+V+VR|                                                                           |
|   t4   |                     |      `TextureCube<float4>`      |             TexEnvSampler            |                                                  [package/Shaders/Lighting.hlsl:562](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L562)                                                  | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |          TexGrayscaleSampler         |                                                    [package/Shaders/Effect.hlsl:418](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L418)                                                    | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |         TexLandColor5Sampler         |                                                  [package/Shaders/Lighting.hlsl:510](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L510)                                                  | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |          TexParallaxSampler          |                                                  [package/Shaders/Lighting.hlsl:567](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L567)                                                  | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |         TexSubsurfaceSampler         |                                                  [package/Shaders/RunGrass.hlsl:379](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L379)                                                  | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |             TintMask4Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L32)                                               | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |           snowSpecAlphaTex           |                                             [package/Shaders/ISSAOComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L25)                                             | P+V+VR|                                                                           |
|   t4   |   Screen Space GI   |        `Texture2D<half4>`       |             srcGiSpecular            |               [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L10)               | P+V+VR|                                                                           |
|   t4   |   Screen Space GI   |       `Texture2D<float2>`       |               srcIlCoCg              |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L16)                   | P+V+VR|                                                                           |
|   t4   |   Screen Space GI   |       `Texture2D<float4>`       |             srcMotionVec             |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L11)         | P+V+VR|                                                                           |
|   t4   |                     |       `Texture2D<float4>`       |             waterMaskTex             |                                               [package/Shaders/ISWaterBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L24)                                               | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |             DirDiffuseTex            |                                        [package/Shaders/ISLightingComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L25)                                        | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |           MotionVectorsTex           |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L26)                                  | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |             Normals02Tex             |                                                     [package/Shaders/Water.hlsl:322](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L322)                                                     | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float3>`       |          ReflectanceTexture          |                                        [package/Shaders/DeferredCompositeCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L21)                                        | P+V+VR|                                                                           |
|   t5   |                     |        `Texture2D<float>`       |             SsgiAoTexture            |                                         [package/Shaders/AmbientCompositeCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L22)                                         | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |           TexEnvMaskSampler          |                                                  [package/Shaders/Lighting.hlsl:563](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L563)                                                  | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |         TexLandColor6Sampler         |                                                  [package/Shaders/Lighting.hlsl:511](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L511)                                                  | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |            TexRMAOSSampler           |                                                  [package/Shaders/Lighting.hlsl:568](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L568)                                                  | P+V+VR|                                                                           |
|   t5   |                     |        `Texture2D<uint4>`       |           TexStencilSampler          |                                                   [package/Shaders/Utility.hlsl:310](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L310)                                                   | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |             TintMask5Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L33)                                               | P+V+VR|                                                                           |
|   t5   |                     |       `Texture2D<float4>`       |             shadowMaskTex            |                                             [package/Shaders/ISSAOComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L26)                                             | P+V+VR|                                                                           |
|   t5   |   Screen Space GI   |        `Texture2D<half3>`       |            srcPrevAmbient            |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L12)         | P+V+VR|                                                                           |
|   t5   |   Screen Space GI   |        `Texture2D<float>`       |               srcPrevAo              |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L44)                     | P+V+VR|                                                                           |
|   t50  |     Skylighting     |         `Texture3D<sh2>`        |         SkylightingProbeArray        |                      [features/Skylighting/Shaders/Skylighting/Skylighting.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Skylighting/Shaders/Skylighting/Skylighting.hlsli#L12)                      | P+V+VR|                                                                           |
|   t55  |   Terrain Blending  |       `Texture2D<float4>`       |      TerrainBlendingMaskTexture      |         [features/Terrain Blending/Shaders/TerrainBlending/TerrainBlending.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Blending/Shaders/TerrainBlending/TerrainBlending.hlsli#L5)         | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |            DirSpecularTex            |                                        [package/Shaders/ISLightingComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L26)                                        | P+V+VR|                                                                           |
|   t6   |                     |      `TextureCube<float3>`      |              EnvTexture              |                                        [package/Shaders/DeferredCompositeCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L22)                                        | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |             Normals03Tex             |                                                     [package/Shaders/Water.hlsl:323](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L323)                                                     | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |           PreviousDepthTex           |                                  [package/Shaders/ISApplyVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L27)                                  | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |             SSRSourceTex             |                                             [package/Shaders/ISSAOComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L27)                                             | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |             SsgiYTexture             |                                         [package/Shaders/AmbientCompositeCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L23)                                         | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |            TexGlowSampler            |                                                  [package/Shaders/Lighting.hlsl:571](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L571)                                                  | P+V+VR|                                                                           |
|   t6   |                     |       `Texture2D<float4>`       |             TintMask6Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L34)                                               | P+V+VR|                                                                           |
|   t6   |   Screen Space GI   |       `Texture2D<float4>`       |               srcPrevY               |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L45)                     | P+V+VR|                                                                           |
|   t60  |   Terrain Shadows   |       `Texture2D<float2>`       |          ShadowHeightTexture         |            [features/Terrain Shadows/Shaders/TerrainShadows/TerrainShadows.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Shadows/Shaders/TerrainShadows/TerrainShadows.hlsli#L3)            | P+V+VR|                                                                           |
|   t65  |    Water Effects    |       `Texture2D<float4>`       |             WaterCaustics            |                 [features/Water Effects/Shaders/WaterEffects/WaterCaustics.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Water%20Effects/Shaders/WaterEffects/WaterCaustics.hlsli#L1)                 | P+V+VR|                                                                           |
|   t7   |                     |       `Texture2D<float4>`       |               DepthTex               |                                                     [package/Shaders/Water.hlsl:324](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L324)                                                     | P+V+VR|                                                                           |
|   t7   |                     |      `TextureCube<float3>`      |         EnvReflectionsTexture        |                                        [package/Shaders/DeferredCompositeCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L23)                                        | P+V+VR|                                                                           |
|   t7   |                     |       `Texture2D<float4>`       |             ShadowMaskTex            |                                        [package/Shaders/ISLightingComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L27)                                        | P+V+VR|                                                                           |
|   t7   |                     |       `Texture2D<float2>`       |            SsgiCoCgTexture           |                                         [package/Shaders/AmbientCompositeCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L24)                                         | P+V+VR|                                                                           |
|   t7   |                     |       `Texture2D<float4>`       |          TexGrayscaleSampler         |                                                   [package/Shaders/Utility.hlsl:312](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L312)                                                   | P+V+VR|                                                                           |
|   t7   |                     |       `Texture2D<float4>`       |             TintMask7Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L35)                                               | P+V+VR|                                                                           |
|   t7   |   Screen Space GI   |        `Texture2D<half>`        |               srcPrevAo              |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L14)         | P+V+VR|                                                                           |
|   t7   |   Screen Space GI   |       `Texture2D<float2>`       |              srcPrevCoCg             |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L46)                     | P+V+VR|                                                                           |
|   t70  |   Wetness Effects   |       `Texture2D<float4>`       |          TexPrecipOcclusion          |            [features/Wetness Effects/Shaders/WetnessEffects/WetnessEffects.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Wetness%20Effects/Shaders/WetnessEffects/WetnessEffects.hlsli#L5)            | P+V+VR|                                                                           |
|   t73  |    Hair Specular    |        `Texture2D<float>`       |            TexTangentShift           |                                 [features/Hair Specular/Shaders/Hair/Hair.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Hair%20Specular/Shaders/Hair/Hair.hlsli#L10)                                 | P+V+VR|                                                                           |
|   t76  |         IBL         |         `Texture2D<sh2>`        |           DiffuseIBLTexture          |                                              [features/IBL/Shaders/IBL/IBL.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/IBL.hlsli#L13)                                              | P+V+VR|                                                                           |
|   t8   |                     |       `Texture2D<float4>`       |              FlowMapTex              |                                                     [package/Shaders/Water.hlsl:325](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L325)                                                     | P+V+VR|                                                                           |
|   t8   |                     |         `Texture3D<sh2>`        |         SkylightingProbeArray        |                                        [package/Shaders/DeferredCompositeCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L31)                                        | P+V+VR|                                                                           |
|   t8   |                     |       `Texture2D<float4>`       |         TexLandNormal2Sampler        |                                                  [package/Shaders/Lighting.hlsl:513](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L513)                                                  | P+V+VR|                                                                           |
|   t8   |                     |       `Texture2D<float4>`       |            TexLayerSampler           |                                                  [package/Shaders/Lighting.hlsl:574](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L574)                                                  | P+V+VR|                                                                           |
|   t8   |                     |       `Texture2D<float4>`       |         TexProjNormalSampler         |                                                  [package/Shaders/Lighting.hlsl:576](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L576)                                                  | P+V+VR|                                                                           |
|   t8   |                     |       `Texture2D<float4>`       |             TintMask8Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L36)                                               | P+V+VR|                                                                           |
|   t8   |   Screen Space GI   |       `Texture2D<float4>`       |           srcPrevGISpecular          |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L47)                     | P+V+VR|                                                                           |
|   t8   |   Screen Space GI   |        `Texture2D<half4>`       |              srcPrevIlY              |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L15)         | P+V+VR|                                                                           |
|   t80  |                     |       `Texture2D<float4>`       |      TexLandDisplacement0Sampler     |                                                  [package/Shaders/Lighting.hlsl:528](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L528)                                                  | P+V+VR|                                                                           |
|   t81  |                     |       `Texture2D<float4>`       |      TexLandDisplacement1Sampler     |                                                  [package/Shaders/Lighting.hlsl:529](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L529)                                                  | P+V+VR|                                                                           |
|   t82  |                     |       `Texture2D<float4>`       |      TexLandDisplacement2Sampler     |                                                  [package/Shaders/Lighting.hlsl:530](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L530)                                                  | P+V+VR|                                                                           |
|   t83  |                     |       `Texture2D<float4>`       |      TexLandDisplacement3Sampler     |                                                  [package/Shaders/Lighting.hlsl:531](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L531)                                                  | P+V+VR|                                                                           |
|   t84  |                     |       `Texture2D<float4>`       |      TexLandDisplacement4Sampler     |                                                  [package/Shaders/Lighting.hlsl:532](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L532)                                                  | P+V+VR|                                                                           |
|   t85  |                     |       `Texture2D<float4>`       |      TexLandDisplacement5Sampler     |                                                  [package/Shaders/Lighting.hlsl:533](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L533)                                                  | P+V+VR|                                                                           |
|   t87  |                     |       `Texture2D<float4>`       |         TexLandRMAOS2Sampler         |                                                  [package/Shaders/Lighting.hlsl:536](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L536)                                                  | P+V+VR|                                                                           |
|   t88  |                     |       `Texture2D<float4>`       |         TexLandRMAOS3Sampler         |                                                  [package/Shaders/Lighting.hlsl:537](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L537)                                                  | P+V+VR|                                                                           |
|   t89  |                     |       `Texture2D<float4>`       |         TexLandRMAOS4Sampler         |                                                  [package/Shaders/Lighting.hlsl:538](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L538)                                                  | P+V+VR|                                                                           |
|   t9   |                     |       `Texture2D<float4>`       |           FlowMapNormalsTex          |                                                     [package/Shaders/Water.hlsl:326](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L326)                                                     | P+V+VR|                                                                           |
|   t9   |                     |       `Texture2D<float4>`       |          TexBackLightSampler         |                                                  [package/Shaders/Lighting.hlsl:579](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L579)                                                  | P+V+VR|                                                                           |
|   t9   |                     |       `Texture2D<float4>`       |         TexLandNormal3Sampler        |                                                  [package/Shaders/Lighting.hlsl:514](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L514)                                                  | P+V+VR|                                                                           |
|   t9   |                     |       `Texture2D<float4>`       |             TintMask9Tex             |                                               [package/Shaders/ISAlphaBlend.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L37)                                               | P+V+VR|                                                                           |
|   t9   |   Screen Space GI   |        `Texture2D<half2>`       |             srcPrevIlCoCg            |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L16)         | P+V+VR|                                                                           |
|   t90  |                     |       `Texture2D<float4>`       |         TexLandRMAOS5Sampler         |                                                  [package/Shaders/Lighting.hlsl:539](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L539)                                                  | P+V+VR|                                                                           |
|   t91  |                     |       `Texture2D<float4>`       |         TexLandRMAOS6Sampler         |                                                  [package/Shaders/Lighting.hlsl:540](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L540)                                                  | P+V+VR|                                                                           |
|   t92  |                     |       `Texture2D<float4>`       |         TexLandTHDisp0Sampler        |                                                  [package/Shaders/Lighting.hlsl:519](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L519)                                                  | P+V+VR|                                                                           |
|   t93  |                     |       `Texture2D<float4>`       |         TexLandTHDisp1Sampler        |                                                  [package/Shaders/Lighting.hlsl:520](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L520)                                                  | P+V+VR|                                                                           |
|   t94  |                     |       `Texture2D<float4>`       |         TexLandTHDisp2Sampler        |                                                  [package/Shaders/Lighting.hlsl:521](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L521)                                                  | P+V+VR|                                                                           |
|   t95  |                     |       `Texture2D<float4>`       |         TexLandTHDisp3Sampler        |                                                  [package/Shaders/Lighting.hlsl:522](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L522)                                                  | P+V+VR|                                                                           |
|   t96  |                     |       `Texture2D<float4>`       |         TexLandTHDisp4Sampler        |                                                  [package/Shaders/Lighting.hlsl:523](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L523)                                                  | P+V+VR|                                                                           |
|   t97  |                     |       `Texture2D<float4>`       |         TexLandTHDisp5Sampler        |                                                  [package/Shaders/Lighting.hlsl:524](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L524)                                                  | P+V+VR|                                                                           |
|   u0   |                     |       `RWTexture2D<float>`      |               AlphaMask              |                                  [package/Shaders/Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Upscaling/EncodeTexturesCS.hlsl#L3)                                  | P+V+VR|                                                                           |
|   u0   |   Terrain Blending  |       `RWTexture2D<float>`      |          BlendedDepthTexture         |               [features/Terrain Blending/Shaders/TerrainBlending/DepthBlend.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Blending/Shaders/TerrainBlending/DepthBlend.hlsl#L1)               | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture3D<float4>`      |               DensityRW              |                             [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L16)                             | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture3D<float4>`      |               DensityRW              |                              [package/Shaders/ISVolumetricLightingRaymarchCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L6)                              | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture2D<float3>`      |                 Dest                 |                                        [package/Shaders/Upscaling/RCAS/RCAS.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Upscaling/RCAS/RCAS.hlsl#L38)                                        | P+V+VR|                                                                           |
|   u0   |         IBL         |        `RWTexture2D<sh2>`       |              IBLTexture              |                                       [features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/IBL/Shaders/IBL/DiffuseIBLCS.hlsl#L7)                                       | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture2D<float4>`      |                MainRW                |                                         [package/Shaders/AmbientCompositeCS.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L32)                                         | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture2D<float4>`      |                MainRW                |                                        [package/Shaders/DeferredCompositeCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L15)                                        | P+V+VR|                                                                           |
|   u0   |   Frame Generation  |       `RWTexture2D<float>`      |             OutputTexture            |[features/Frame Generation/Shaders/FrameGeneration/CopyDepthToSharedBufferCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Frame%20Generation/Shaders/FrameGeneration/CopyDepthToSharedBufferCS.hlsl#L2)| P+V+VR|                                                                           |
|   u0   |   Terrain Shadows   |      `RWTexture2D<float2>`      |          RWTexShadowHeights          |            [features/Terrain Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L2)            | P+V+VR|                                                                           |
|   u0   |Subsurface Scattering|      `RWTexture2D<float4>`      |                 SSSRW                | [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L1) | P+V+VR|                                                                           |
|   u0   |                     |`RWStructuredBuffer<PerGeometry>`|              ShadowData              |                                          [package/Shaders/CopyShadowDataCS.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L100)                                          | P+V+VR|    [Mismatched (`PerGeometry`)](#hlsl-pergeometry-copyshadowdatacshlsl)   |
|   u0   |   Light Limit Fix   |`RWStructuredBuffer<ClusterAABB>`|               clusters               |         [features/Light Limit Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L24)         | P+V+VR|               [`ClusterAABB`](#hlsl-clusteraabb-commonhlsli)              |
|   u0   |   Light Limit Fix   |    `RWStructuredBuffer<uint>`   |           lightIndexCounter          |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L14)          | P+V+VR|                                                                           |
|   u0   |   Screen Space GI   |       `RWTexture2D<half>`       |                 outAo                |               [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L12)               | P+V+VR|                                                                           |
|   u0   |   Screen Space GI   |       `RWTexture2D<float>`      |               outDepth0              |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L20)        | P+V+VR|                                                                           |
|   u0   |     Skylighting     |        `RWTexture3D<sh2>`       |             outProbeArray            |                     [features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl#L6)                     | P+V+VR|                                                                           |
|   u0   |   Screen Space GI   |      `RWTexture2D<float3>`      |           outRadianceDisocc          |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L19)         | P+V+VR|                                                                           |
|   u0   |                     |      `RWTexture2D<float4>`      |               tex_noise              |                                   [package/Shaders/Common/Glints/noisegen.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Glints/noisegen.cs.hlsl#L1)                                   | P+V+VR|                                                                           |
|   u1   |                     |      `RWTexture3D<float4>`      |             DensityCopyRW            |                             [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L17)                             | P+V+VR|                                                                           |
|   u1   |                     |      `RWTexture2D<float3>`      |           DiffuseAmbientRW           |                                         [package/Shaders/AmbientCompositeCS.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/AmbientCompositeCS.hlsl#L34)                                         | P+V+VR|                                                                           |
|   u1   |                     |      `RWTexture2D<float4>`      |      NormalTAAMaskSpecularMaskRW     |                                        [package/Shaders/DeferredCompositeCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L16)                                        | P+V+VR|                                                                           |
|   u1   |   Light Limit Fix   |    `RWStructuredBuffer<uint>`   |            lightIndexList            |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L15)          | P+V+VR|                                                                           |
|   u1   |     Skylighting     |       `RWTexture3D<uint>`       |          outAccumFramesArray         |                     [features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Skylighting/Shaders/Skylighting/UpdateProbesCS.hlsl#L7)                     | P+V+VR|                                                                           |
|   u1   |   Screen Space GI   |       `RWTexture2D<float>`      |               outDepth1              |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L21)        | P+V+VR|                                                                           |
|   u1   |   Screen Space GI   |      `RWTexture2D<float4>`      |                outIlY                |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L19)                   | P+V+VR|                                                                           |
|   u1   |   Screen Space GI   |       `RWTexture2D<half4>`      |                outIlY                |               [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L13)               | P+V+VR|                                                                           |
|   u1   |   Screen Space GI   |      `RWTexture2D<float4>`      |                 outY                 |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L50)                     | P+V+VR|                                                                           |
|   u2   |                     |      `RWTexture2D<float2>`      |            MotionVectorsRW           |                                        [package/Shaders/DeferredCompositeCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DeferredCompositeCS.hlsl#L17)                                        | P+V+VR|                                                                           |
|   u2   |   Light Limit Fix   | `RWStructuredBuffer<LightGrid>` |               lightGrid              |          [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L16)          | P+V+VR|                 [`LightGrid`](#hlsl-lightgrid-commonhlsli)                |
|   u2   |   Screen Space GI   |      `RWTexture2D<float2>`      |                outCoCg               |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L51)                     | P+V+VR|                                                                           |
|   u2   |   Screen Space GI   |       `RWTexture2D<float>`      |               outDepth2              |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L22)        | P+V+VR|                                                                           |
|   u2   |   Screen Space GI   |      `RWTexture2D<float2>`      |               outIlCoCg              |                   [features/Screen Space GI/Shaders/ScreenSpaceGI/blur.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/blur.cs.hlsl#L20)                   | P+V+VR|                                                                           |
|   u2   |   Screen Space GI   |       `RWTexture2D<half2>`      |               outIlCoCg              |               [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L14)               | P+V+VR|                                                                           |
|   u2   |   Screen Space GI   |       `RWTexture2D<float>`      |             outRemappedAo            |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L21)         | P+V+VR|                                                                           |
|   u3   |   Screen Space GI   |       `RWTexture2D<float>`      |               outDepth3              |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L23)        | P+V+VR|                                                                           |
|   u3   |   Screen Space GI   |      `RWTexture2D<float4>`      |             outGISpecular            |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L52)                     | P+V+VR|                                                                           |
|   u3   |   Screen Space GI   |       `RWTexture2D<half4>`      |             outGiSpecular            |               [features/Screen Space GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L15)               | P+V+VR|                                                                           |
|   u3   |   Screen Space GI   |      `RWTexture2D<float4>`      |            outRemappedIlY            |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L22)         | P+V+VR|                                                                           |
|   u4   |   Screen Space GI   |       `RWTexture2D<float>`      |               outDepth4              |        [features/Screen Space GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L24)        | P+V+VR|                                                                           |
|   u4   |   Screen Space GI   |       `RWTexture2D<half3>`      |              outPrevGeo              |                     [features/Screen Space GI/Shaders/ScreenSpaceGI/gi.cs.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/gi.cs.hlsl#L53)                     | P+V+VR|                                                                           |
|   u4   |   Screen Space GI   |      `RWTexture2D<float2>`      |           outRemappedIlCoCg          |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L23)         | P+V+VR|                                                                           |
|   u5   |   Screen Space GI   |      `RWTexture2D<float4>`      |       outRemappedPrevGISpecular      |         [features/Screen Space GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L24)         | P+V+VR|                                                                           |

# Struct Comparison Results
---

## HLSL `SpecularMapFilterSettings` (SpecularIrradianceCS.hlsl)
**HLSL File:** [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L15)

**C++**: `SpecularMapFilterSettingsCB`
**C++ File:** [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)

**Match Score:** 0.74

<details open>
<summary>1 Field Differences</summary>

|HLSL Type|HLSL Field|       C++ Type       |       C++ Field       |
|---------|----------|----------------------|-----------------------|
|  float  | roughness|         float        |       roughness       |
|         |          |<ins>**_float_**</ins>|<ins>**_pad[3]_**</ins>|
</details>

### Summary:
- Exact Field Matches: 1
- High Similarity Field Matches: 0
- Total HLSL Fields: 1
- Total C++ Fields: 1
- Field Name Differences: 1
- Field Type Differences: 1

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                   File                                                                   |Fields|Similarity|
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|SpecularMapFilterSettingsCB|   [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)   |   1  |   0.74   |
|          Settings         |    [src/Features/GrassCollision.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L18)    |   1  |   0.56   |
|          Settings         |[src/Features/InteriorSunShadows.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/InteriorSunShadows.h#L23)|   1  |   0.56   |
|          Settings         |    [src/Features/TerrainShadows.h:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L19)    |   1  |   0.56   |
|         PixelData         | [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68) |   1  |   0.50   |
</details>

---

## HLSL `UpdateData` (UpdateCubemapCS.hlsl)
**HLSL File:** [features/Dynamic Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Dynamic%20Cubemaps/Shaders/DynamicCubemaps/UpdateCubemapCS.hlsl#L53)

**C++**: `UpdateCubemapCB`
**C++ File:** [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)

**Match Score:** 0.78

<details open>
<summary>2 Field Differences</summary>

|HLSL Type|                HLSL Field               |C++ Type|                C++ Field               |
|---------|-----------------------------------------|--------|----------------------------------------|
|  float3 |<ins>**_CameraPreviousPosAdjust2_**</ins>| float3 |<ins>**_CameraPreviousPosAdjust_**</ins>|
|   uint  |         <ins>**_padb10_**</ins>         |  uint  |          <ins>**_pad0_**</ins>         |
</details>

### Summary:
- Exact Field Matches: 0
- High Similarity Field Matches: 1
- Total HLSL Fields: 1
- Total C++ Fields: 1
- Field Name Differences: 2
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                                File                                                                                |Fields|Similarity|
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|      UpdateCubemapCB      |                [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)                |   1  |   0.78   |
|        DispatchData       |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L39)|   2  |   0.43   |
|        PositionOpt        |                  [src/Features/LightLimitFix.h:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L32)                  |   1  |   0.41   |
|         PixelData         |              [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)              |   1  |   0.41   |
|SpecularMapFilterSettingsCB|                [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)                |   1  |   0.40   |
</details>


## Composite Buffer: GrassCollisionPerFrame

### HLSL `CollisionData` (GrassCollision.hlsli)
**HLSL File:** [features/Grass Collision/Shaders/GrassCollision/GrassCollision.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Grass%20Collision/Shaders/GrassCollision/GrassCollision.hlsli#L3)

**C++**: `CollisionData`
**C++ File:** [src/Features/GrassCollision.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L23)

**Match Score:** 1.00

<details>
<summary>0 Field Differences</summary>

|HLSL Type|HLSL Field|C++ Type|C++ Field|
|---------|----------|--------|---------|
|  float4 | centre[2]| float4 |centre[2]|
</details>

#### Summary:
- Exact Field Matches: 1
- High Similarity Field Matches: 0
- Total HLSL Fields: 1
- Total C++ Fields: 1
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
| CollisionData|   [src/Features/GrassCollision.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L23)   |   1  |   1.00   |
|   PerFrame   |   [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)   |   2  |   0.43   |
|   PixelData  |[src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)|   1  |   0.40   |
|  ClusterAABB |    [src/Features/LightLimitFix.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L51)    |   2  |   0.38   |
|   LightData  |    [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)    |   9  |   0.35   |
</details>

---

## HLSL `PerFrame` (ClusterBuildingCS.hlsl)
**HLSL File:** [features/Light Limit Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L3)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                               File                                                               |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.64   |
|LightBuildingCB| [src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64) |   3  |   0.52   |
|    PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.52   |
|    PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.50   |
|    PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.49   |
</details>

---

## HLSL `PerFrame` (ClusterCullingCS.hlsl)
**HLSL File:** [features/Light Limit Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L3)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.47   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.47   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.46   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.46   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.45   |
</details>

---

## HLSL `SSGICB` (common.hlsli)
**HLSL File:** [features/Screen Space GI/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen%20Space%20GI/Shaders/ScreenSpaceGI/common.hlsli#L26)

**C++**: `SSGICB`
**C++ File:** [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77)

**Match Score:** 1.00

<details>
<summary>0 Field Differences</summary>

|       HLSL Type       |          HLSL Field         |        C++ Type       |            C++ Field           |
|-----------------------|-----------------------------|-----------------------|--------------------------------|
|        float4x4       |      PrevInvViewMat[2]      |        float4x4       |        PrevInvViewMat[2]       |
|<ins>**_float4_**</ins>|<ins>**_NDCToViewMul_**</ins>|<ins>**_float2_**</ins>|<ins>**_NDCToViewMul[2]_**</ins>|
|<ins>**_float4_**</ins>|<ins>**_NDCToViewAdd_**</ins>|<ins>**_float2_**</ins>|<ins>**_NDCToViewAdd[2]_**</ins>|
|         float2        |            TexDim           |         float2        |             TexDim             |
|         float2        |          RcpTexDim          |         float2        |            RcpTexDim           |
|         float2        |           FrameDim          |         float2        |            FrameDim            |
|         float2        |         RcpFrameDim         |         float2        |           RcpFrameDim          |
|          uint         |          FrameIndex         |          uint         |           FrameIndex           |
|          uint         |          NumSlices          |          uint         |            NumSlices           |
|          uint         |           NumSteps          |          uint         |            NumSteps            |
|         float         |       MinScreenRadius       |         float         |         MinScreenRadius        |
|         float         |           AORadius          |         float         |            AORadius            |
|         float         |           GIRadius          |         float         |            GIRadius            |
|         float         |         EffectRadius        |         float         |          EffectRadius          |
|         float         |          Thickness          |         float         |            Thickness           |
|         float2        |        DepthFadeRange       |         float2        |         DepthFadeRange         |
|         float         |     DepthFadeScaleConst     |         float         |       DepthFadeScaleConst      |
|         float         |         GISaturation        |         float         |          GISaturation          |
|         float         |         GIBounceFade        |         float         |          GIBounceFade          |
|         float         |    GIDistanceCompensation   |         float         |     GIDistanceCompensation     |
|         float         |    GICompensationMaxDist    |         float         |      GICompensationMaxDist     |
|         float         |           AOPower           |         float         |             AOPower            |
|         float         |          GIStrength         |         float         |           GIStrength           |
|         float         |      DepthDisocclusion      |         float         |        DepthDisocclusion       |
|         float         |      NormalDisocclusion     |         float         |       NormalDisocclusion       |
|          uint         |        MaxAccumFrames       |          uint         |         MaxAccumFrames         |
|         float         |          BlurRadius         |         float         |           BlurRadius           |
|         float         |    DistanceNormalisation    |         float         |      DistanceNormalisation     |
|<ins>**_float2_**</ins>|     <ins>**_pad_**</ins>    | <ins>**_float_**</ins>|     <ins>**_pad[2]_**</ins>    |
</details>

### Summary:
- Exact Field Matches: 26
- High Similarity Field Matches: 3
- Total HLSL Fields: 28
- Total C++ Fields: 28
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                              File                                                              |Fields|Similarity|
|-----------------|--------------------------------------------------------------------------------------------------------------------------------|------|----------|
|      SSGICB     |[src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77)|  28  |   1.11   |
|   SharedDataCB  |                [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                |  13  |   0.23   |
|  SkylightingCB  |  [src/Features/Skylighting.h:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L43)  |   7  |   0.23   |
| LightBuildingCB |[src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64)|   3  |   0.22   |
|StrictLightDataCB|[src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89)|  11  |   0.20   |
</details>

---

## HLSL `PerFrame` (RaymarchCS.hlsl)
**HLSL File:** [features/Screen-Space Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Screen-Space%20Shadows/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L10)

**C++**: `RaymarchCB`
**C++ File:** [src/Features/ScreenSpaceShadows.h:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L29)

**Match Score:** 0.65

<details open>
<summary>3 Field Differences</summary>

|       HLSL Type       |             HLSL Field             |       C++ Type       |               C++ Field               |
|-----------------------|------------------------------------|----------------------|---------------------------------------|
|<ins>**_float4_**</ins>|  <ins>**_LightCoordinate_**</ins>  |<ins>**_float_**</ins>|  <ins>**_LightCoordinate[4]_**</ins>  |
| <ins>**_int2_**</ins> |     <ins>**_WaveOffset_**</ins>    | <ins>**_int_**</ins> |     <ins>**_WaveOffset[2]_**</ins>    |
|         float         |            FarDepthValue           |         float        |             FarDepthValue             |
|         float         |           NearDepthValue           |         float        |             NearDepthValue            |
|<ins>**_float2_**</ins>|<ins>**_InvDepthTextureSize_**</ins>|<ins>**_float_**</ins>|<ins>**_InvDepthTextureSize[2]_**</ins>|
|         float2        |             DynamicRes             |        float2        |               DynamicRes              |
|         float         |          SurfaceThickness          |         float        |            SurfaceThickness           |
|         float         |          BilinearThreshold         |         float        |           BilinearThreshold           |
|         float         |           ShadowContrast           |         float        |             ShadowContrast            |
|                       |                                    | <ins>**_uint_**</ins>|        <ins>**_Enable_**</ins>        |
|                       |                                    | <ins>**_uint_**</ins>|      <ins>**_SampleCount_**</ins>     |
|                       |                                    | <ins>**_uint_**</ins>|        <ins>**_pad0[3]_**</ins>       |
</details>

### Summary:
- Exact Field Matches: 6
- High Similarity Field Matches: 3
- Total HLSL Fields: 9
- Total C++ Fields: 11
- Field Name Differences: 3
- Field Type Differences: 3

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  RaymarchCB  |[src/Features/ScreenSpaceShadows.h:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L29)|  11  |   0.65   |
|  RaymarchCB  |[src/Features/ScreenSpaceShadows.h:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L29)|   7  |   0.61   |
|   PerFrame   |    [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)    |   2  |   0.49   |
|   PerFrame   |    [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)    |   4  |   0.47   |
|   PerFrame   |    [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)    |   6  |   0.45   |
</details>

---

## HLSL `PerFrameSSS` (SeparableSSSCS.hlsl)
**HLSL File:** [features/Subsurface Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Subsurface%20Scattering/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L9)

**C++**: `BlurCB`
**C++ File:** [src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)

**Match Score:** 0.57

<details open>
<summary>3 Field Differences</summary>

|       HLSL Type       |       HLSL Field       |        C++ Type       |          C++ Field         |
|-----------------------|------------------------|-----------------------|----------------------------|
|<ins>**_float4_**</ins>|<ins>**_Kernels_**</ins>|<ins>**_Kernel_**</ins>| <ins>**_BaseKernel_**</ins>|
|                       |                        |<ins>**_Kernel_**</ins>|<ins>**_HumanKernel_**</ins>|
|         float4        |       BaseProfile      |         float4        |         BaseProfile        |
|         float4        |      HumanProfile      |         float4        |        HumanProfile        |
|         float         |        SSSS_FOVY       |         float         |          SSSS_FOVY         |
|                       |                        | <ins>**_uint_**</ins> |   <ins>**_pad[3]_**</ins>  |
</details>

### Summary:
- Exact Field Matches: 3
- High Similarity Field Matches: 0
- Total HLSL Fields: 4
- Total C++ Fields: 5
- Field Name Differences: 3
- Field Type Differences: 2

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    BlurCB    |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.57   |
|    BlurCB    |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.47   |
|   PerFrame   |      [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)      |   2  |   0.45   |
|   PerFrame   |      [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)      |   6  |   0.41   |
|   PerFrame   |       [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)       |   4  |   0.39   |
</details>

---

## HLSL `ShadowUpdateCB` (ShadowUpdate.cs.hlsl)
**HLSL File:** [features/Terrain Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Shadows/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L4)

**C++**: `ShadowUpdateCB`
**C++ File:** [src/Features/TerrainShadows.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L38)

**Match Score:** 1.00

<details open>
<summary>1 Field Differences</summary>

|       HLSL Type      |     HLSL Field     |       C++ Type      |      C++ Field      |
|----------------------|--------------------|---------------------|---------------------|
|        float2        |     LightPxDir     |        float2       |      LightPxDir     |
|        float2        |     LightDeltaZ    |        float2       |     LightDeltaZ     |
|         uint         |    StartPxCoord    |         uint        |     StartPxCoord    |
|        float2        |       PxSize       |        float2       |        PxSize       |
|<ins>**_float_**</ins>|<ins>**_pad_**</ins>|<ins>**_uint_**</ins>|<ins>**_pad0_**</ins>|
|        float2        |      PosRange      |        float2       |       PosRange      |
|        float2        |       ZRange       |        float2       |        ZRange       |
</details>

### Summary:
- Exact Field Matches: 6
- High Similarity Field Matches: 0
- Total HLSL Fields: 6
- Total C++ Fields: 6
- Field Name Differences: 1
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                                     File                                                                     |Fields|Similarity|
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  ShadowUpdateCB |      [src/Features/TerrainShadows.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L38)      |   6  |   1.10   |
|HeightMapMetadata|      [src/Features/TerrainShadows.h:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L27)      |   5  |   0.34   |
|     Settings    |        [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)        |  11  |   0.31   |
|StrictLightDataCB|       [src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89)       |   3  |   0.30   |
|      BlurCB     |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.30   |
</details>

---

## HLSL `PerGeometry` (BloodSplatter.hlsl)
**HLSL File:** [package/Shaders/BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/BloodSplatter.hlsl#L63)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                   File                                                                   |Fields|Similarity|
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|         PerGeometry        |                   [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                   |  12  |   0.46   |
|          PixelData         | [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68) |   1  |   0.33   |
|VolumetricLightingDescriptor|           [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)           |   1  |   0.31   |
|          Settings          |    [src/Features/GrassCollision.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L18)    |   1  |   0.29   |
|          Settings          |[src/Features/InteriorSunShadows.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/InteriorSunShadows.h#L23)|   1  |   0.29   |
</details>

---

## HLSL `PerFrame` (CopyShadowDataCS.hlsl)
**HLSL File:** [package/Shaders/CopyShadowDataCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L19)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 5
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.57   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.46   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.44   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.44   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.41   |
</details>

---

## HLSL `PerFrame2` (CopyShadowDataCS.hlsl)
**HLSL File:** [package/Shaders/CopyShadowDataCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L28)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 28
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.39   |
|  FrameBuffer |            [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)            |  15  |   0.31   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.30   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.29   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.29   |
</details>

---

## HLSL `PerTechnique` (DistantTree.hlsl)
**HLSL File:** [package/Shaders/DistantTree.hlsl:137](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L137)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                                File                                                                                |Fields|Similarity|
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |                  [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)                  |   4  |   0.37   |
|   PerFrame   |                 [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)                 |   4  |   0.37   |
|   PerFrame   |                 [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)                 |   6  |   0.35   |
| DispatchList |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L45)|   4  |   0.34   |
|   Settings   |                               [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                               |   8  |   0.33   |
</details>

---

## HLSL `PerGeometry` (DistantTree.hlsl)
**HLSL File:** [package/Shaders/DistantTree.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L48)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.42   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.23   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.23   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.21   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.19   |
</details>

---

## HLSL `AlphaTestRefCB` (DistantTree.hlsl)
**HLSL File:** [package/Shaders/DistantTree.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L124)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.49   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.34   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.31   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.30   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.29   |
</details>

---

## HLSL `PerFrame` (DistantTree.hlsl)
**HLSL File:** [package/Shaders/DistantTree.hlsl:130](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/DistantTree.hlsl#L130)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.53   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.51   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.47   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.46   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.46   |
</details>

---

## HLSL `VS_PerFrame` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L94)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.52   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.44   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.43   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.41   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.41   |
</details>

---

## HLSL `PerTechnique` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:458](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L458)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                                File                                                                                |Fields|Similarity|
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |                 [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)                 |   4  |   0.41   |
|   PerFrame   |                  [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)                  |   4  |   0.37   |
|   PerFrame   |                 [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)                 |   6  |   0.35   |
|  VertexColor |               [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)               |   1  |   0.34   |
| DispatchList |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L45)|   4  |   0.34   |
</details>

---

## HLSL `PerMaterial` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:465](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L465)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.40   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.37   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.35   |
|ClimateTimings|       [src/Features/SkySync.h:84](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L84)       |  11  |   0.35   |
</details>

---

## HLSL `PerGeometry` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:472](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L472)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 22
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.47   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.23   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.23   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.22   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.19   |
</details>

---

## HLSL `IndexedTexcoordBuffer` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:150](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L150)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PixelData  |[src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)|   1  |   0.32   |
| DispatchCount|                [src/Utils/Game.h:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Utils/Game.h#L47)                |   2  |   0.21   |
|  VertexColor | [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457) |   1  |   0.21   |
|  FrameBuffer |               [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)               |  15  |   0.20   |
| SharedDataCB |                    [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                    |  13  |   0.18   |
</details>

---

## HLSL `AlphaTestRefCB` (Effect.hlsl)
**HLSL File:** [package/Shaders/Effect.hlsl:452](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Effect.hlsl#L452)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.49   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.34   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.31   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.30   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.29   |
</details>

---

## HLSL `PerGeometry` (ISAlphaBlend.hlsl)
**HLSL File:** [package/Shaders/ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISAlphaBlend.hlsl#L45)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |                  [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                  |  12  |   0.61   |
|   PerFrame   |   [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)   |  30  |   0.32   |
|   LightData  |    [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)    |   9  |   0.31   |
|   PixelData  |[src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)|   1  |   0.31   |
|   LightData  |    [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)    |   9  |   0.30   |
</details>

---

## HLSL `PerGeometry` (ISApplyReflections.hlsl)
**HLSL File:** [package/Shaders/ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyReflections.hlsl#L20)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISApplyVolumetricLighting.hlsl)
**HLSL File:** [package/Shaders/ISApplyVolumetricLighting.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISApplyVolumetricLighting.hlsl#L29)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISBlur.hlsl)
**HLSL File:** [package/Shaders/ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISBlur.hlsl#L19)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.45   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.33   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.29   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.25   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.21   |
</details>

---

## HLSL `PerGeometry` (ISCompositeLensFlareVolumetricLighting.hlsl)
**HLSL File:** [package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L18)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISCopy.hlsl)
**HLSL File:** [package/Shaders/ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISCopy.hlsl#L20)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.49   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.40   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.37   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISDepthOfField.hlsl)
**HLSL File:** [package/Shaders/ISDepthOfField.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDepthOfField.hlsl#L24)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 8
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                               File                                                               |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.46   |
|    PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.35   |
|  FrameBuffer  |            [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)            |  15  |   0.28   |
|    PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.23   |
|LightBuildingCB| [src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64) |   3  |   0.22   |
</details>

---

## HLSL `PerGeometry` (ISDoubleVision.hlsl)
**HLSL File:** [package/Shaders/ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDoubleVision.hlsl#L18)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISDownsample.hlsl)
**HLSL File:** [package/Shaders/ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISDownsample.hlsl#L21)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.46   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.26   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.25   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.22   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.21   |
</details>

---

## HLSL `PerGeometry` (ISExp.hlsl)
**HLSL File:** [package/Shaders/ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISExp.hlsl#L15)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                   File                                                                   |Fields|Similarity|
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         | [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68) |   1  |   0.51   |
|         PerGeometry        |                   [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                   |  12  |   0.45   |
|VolumetricLightingDescriptor|           [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)           |   1  |   0.31   |
|          Settings          |    [src/Features/GrassCollision.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L18)    |   1  |   0.29   |
|          Settings          |[src/Features/InteriorSunShadows.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/InteriorSunShadows.h#L23)|   1  |   0.29   |
</details>

---

## HLSL `PerGeometry` (ISFullScreenVR.hlsl)
**HLSL File:** [package/Shaders/ISFullScreenVR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISFullScreenVR.hlsl#L15)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.41   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.31   |
|   LightData  | [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38) |   9  |   0.28   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.27   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.26   |
</details>

---

## HLSL `PerGeometry` (ISHDR.hlsl)
**HLSL File:** [package/Shaders/ISHDR.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISHDR.hlsl#L29)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 8
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.25   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.23   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.23   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.20   |
</details>

---

## HLSL `PerGeometry` (ISIBLensFlare.hlsl)
**HLSL File:** [package/Shaders/ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISIBLensFlare.hlsl#L20)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 14
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.38   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.33   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.29   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.29   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.27   |
</details>

---

## HLSL `PerGeometry` (ISLightingComposite.hlsl)
**HLSL File:** [package/Shaders/ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLightingComposite.hlsl#L29)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISLocalMap.hlsl)
**HLSL File:** [package/Shaders/ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISLocalMap.hlsl#L16)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
| PermutationCB |                       [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                       |   4  |   0.34   |
</details>

---

## HLSL `PerGeometry` (ISMap.hlsl)
**HLSL File:** [package/Shaders/ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISMap.hlsl#L15)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISNoise.hlsl)
**HLSL File:** [package/Shaders/ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISNoise.hlsl#L43)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 6
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.38   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.33   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.32   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.29   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.27   |
</details>

---

## HLSL `PerGeometry` (ISRadialBlur.hlsl)
**HLSL File:** [package/Shaders/ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRadialBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.41   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
</details>

---

## HLSL `PerGeometry` (ISReflectionsRayTracing.hlsl)
**HLSL File:** [package/Shaders/ISReflectionsRayTracing.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISReflectionsRayTracing.hlsl#L25)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.47   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.40   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.40   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.38   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.34   |
</details>

---

## HLSL `PerGeometry` (ISRefraction.hlsl)
**HLSL File:** [package/Shaders/ISRefraction.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISRefraction.hlsl#L19)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
| PermutationCB |                       [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                       |   4  |   0.34   |
</details>

---

## HLSL `PerGeometry` (ISSAOBlur.hlsl)
**HLSL File:** [package/Shaders/ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISSAOCameraZ.hlsl)
**HLSL File:** [package/Shaders/ISSAOCameraZ.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOCameraZ.hlsl#L16)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISSAOComposite.hlsl)
**HLSL File:** [package/Shaders/ISSAOComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOComposite.hlsl#L29)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 11
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                               File                                                               |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.51   |
|    PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.31   |
|    PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.21   |
|  FrameBuffer  |            [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)            |  15  |   0.21   |
|LightBuildingCB| [src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64) |   3  |   0.21   |
</details>

---

## HLSL `PerGeometry` (ISSAOMinify.hlsl)
**HLSL File:** [package/Shaders/ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSAOMinify.hlsl#L16)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.42   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.40   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.37   |
</details>

---

## HLSL `PerGeometry` (ISSimpleColor.hlsl)
**HLSL File:** [package/Shaders/ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSimpleColor.hlsl#L21)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.47   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISSnowSSS.hlsl)
**HLSL File:** [package/Shaders/ISSnowSSS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISSnowSSS.hlsl#L21)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.48   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISUpsampleDynamicResolution.hlsl)
**HLSL File:** [package/Shaders/ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISUpsampleDynamicResolution.hlsl#L15)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.53   |
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISVolumetricLighting.hlsl)
**HLSL File:** [package/Shaders/ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLighting.hlsl#L17)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 5
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.56   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.26   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.21   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.21   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.20   |
</details>

---

## HLSL `PerTechnique` (ISVolumetricLightingGenerateCS.hlsl)
**HLSL File:** [package/Shaders/ISVolumetricLightingGenerateCS.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingGenerateCS.hlsl#L34)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 28
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                File                                                                |Fields|Similarity|
|---------------|------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    PerFrame   | [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28) |   2  |   0.28   |
|  SharedDataCB |                  [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                  |  13  |   0.21   |
|  PerGeometry  |                [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                |  12  |   0.19   |
|    PerFrame   | [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50) |  30  |   0.15   |
|UpdateCubemapCB|[src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)|   1  |   0.15   |
</details>

---

## HLSL `PerTechnique` (ISVolumetricLightingRaymarchCS.hlsl)
**HLSL File:** [package/Shaders/ISVolumetricLightingRaymarchCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L8)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|UpdateCubemapCB|     [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)     |   1  |   0.39   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.38   |
| PermutationCB |                       [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                       |   4  |   0.37   |
| DispatchCount |                   [src/Utils/Game.h:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Utils/Game.h#L47)                   |   2  |   0.36   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.34   |
</details>

---

## HLSL `PerGeometry` (ISWaterBlend.hlsl)
**HLSL File:** [package/Shaders/ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterBlend.hlsl#L26)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|   PixelData   |   [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)   |   1  |   0.36   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `PerGeometry` (ISWaterDisplacement.hlsl)
**HLSL File:** [package/Shaders/ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterDisplacement.hlsl#L71)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 6
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.38   |
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.37   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.36   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.34   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.29   |
</details>

---

## HLSL `PerGeometry` (ISWaterFlow.hlsl)
**HLSL File:** [package/Shaders/ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWaterFlow.hlsl#L15)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 9
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name |                                                                     File                                                                     |Fields|Similarity|
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    PerFrame    |      [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)      |   2  |   0.38   |
|   PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.37   |
|    PerFrame    |      [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)      |   4  |   0.34   |
|    LightData   |       [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)       |   9  |   0.32   |
|DiffusionProfile|[src/Features/SubsurfaceScattering.h:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L15)|   4  |   0.30   |
</details>

---

## HLSL `PerGeometry` (ISWorldMap.hlsl)
**HLSL File:** [package/Shaders/ISWorldMap.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/ISWorldMap.hlsl#L18)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.49   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.37   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.35   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.35   |
</details>

---

## HLSL `PerTechnique` (Lighting.hlsl)
**HLSL File:** [package/Shaders/Lighting.hlsl:603](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L603)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                                File                                                                                |Fields|Similarity|
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |                 [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)                 |   2  |   0.37   |
| DispatchList |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L45)|   3  |   0.36   |
|   PerFrame   |                 [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)                 |   4  |   0.35   |
| DispatchList |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L45)|   4  |   0.34   |
|ShadowUpdateCB|                 [src/Features/TerrainShadows.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L38)                 |   6  |   0.33   |
</details>

---

## HLSL `PerMaterial` (Lighting.hlsl)
**HLSL File:** [package/Shaders/Lighting.hlsl:610](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L610)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 23
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.28   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.24   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.24   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.22   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.21   |
</details>

---

## HLSL `PerGeometry` (Lighting.hlsl)
**HLSL File:** [package/Shaders/Lighting.hlsl:655](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L655)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 31
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.36   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.33   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.18   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.17   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.17   |
</details>

---

## HLSL `VS_PerFrame` (Lighting.hlsl)
**HLSL File:** [package/Shaders/Lighting.hlsl:161](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L161)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.40   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.34   |
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.33   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.31   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.31   |
</details>

---

## HLSL `AlphaTestRefBuffer` (Lighting.hlsl)
**HLSL File:** [package/Shaders/Lighting.hlsl:697](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Lighting.hlsl#L697)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.47   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.33   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.30   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.29   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.28   |
</details>

---

## HLSL `PerTechnique` (Particle.hlsl)
**HLSL File:** [package/Shaders/Particle.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L38)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                 File                                                                 |Fields|Similarity|
|---------------|--------------------------------------------------------------------------------------------------------------------------------------|------|----------|
| DispatchCount |               [src/Utils/Game.h:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Utils/Game.h#L47)               |   2  |   0.37   |
|    Settings   |              [src/Features/VR.h:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/VR.h#L15)              |   2  |   0.33   |
| VertexPosition|[src/Features/LightLimitFix.cpp:462](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L462)|   1  |   0.29   |
|UpdateCubemapCB| [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41) |   1  |   0.29   |
|  VertexColor  |[src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)|   1  |   0.28   |
</details>

---

## HLSL `PerGeometry` (Particle.hlsl)
**HLSL File:** [package/Shaders/Particle.hlsl:234](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Particle.hlsl#L234)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry  |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.46   |
|  VertexColor  |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.39   |
|    PerFrame   |      [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)      |   4  |   0.37   |
|GlintParameters|                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.35   |
|     Kernel    |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.35   |
</details>

---

## HLSL `cb7` (RunGrass.hlsl)
**HLSL File:** [package/Shaders/RunGrass.hlsl:128](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L128)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                 File                                                                 |Fields|Similarity|
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|       PermutationCB       |                   [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                   |   4  |   0.30   |
|       LightCullingCB      |   [src/Features/LightLimitFix.h:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L72)   |   1  |   0.30   |
|      UpdateCubemapCB      | [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41) |   1  |   0.29   |
|        VertexColor        |[src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)|   1  |   0.26   |
|SpecularMapFilterSettingsCB| [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26) |   1  |   0.26   |
</details>

---

## HLSL `cb8` (RunGrass.hlsl)
**HLSL File:** [package/Shaders/RunGrass.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L133)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    SSGICB    |       [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77)       |  28  |   0.20   |
|    BlurCB    |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.19   |
|    BlurCB    |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.19   |
| SharedDataCB |                       [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                       |  13  |   0.14   |
|  RaymarchCB  |  [src/Features/ScreenSpaceShadows.h:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L29)  |  11  |   0.13   |
</details>

---

## HLSL `PerFrame` (RunGrass.hlsl)
**HLSL File:** [package/Shaders/RunGrass.hlsl:368](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L368)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.61   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.53   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.50   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.49   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.48   |
</details>

---

## HLSL `AlphaTestRefCB` (RunGrass.hlsl)
**HLSL File:** [package/Shaders/RunGrass.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L385)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.49   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.34   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.31   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.30   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.29   |
</details>

---

## HLSL `PerMaterial` (RunGrass.hlsl)
**HLSL File:** [package/Shaders/RunGrass.hlsl:436](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/RunGrass.hlsl#L436)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.42   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.42   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.40   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.35   |
|  ClusterAABB | [src/Features/LightLimitFix.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L51) |   2  |   0.35   |
</details>

---

## HLSL `PerGeometry` (Sky.hlsl)
**HLSL File:** [package/Shaders/Sky.hlsl:171](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L171)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |                  [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                  |  12  |   0.45   |
|   PixelData  |[src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)|   1  |   0.41   |
| DispatchCount|                [src/Utils/Game.h:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Utils/Game.h#L47)                |   2  |   0.30   |
|VertexPosition| [src/Features/LightLimitFix.cpp:462](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L462) |   1  |   0.30   |
|  VertexColor | [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457) |   1  |   0.29   |
</details>

---

## HLSL `AlphaTestRefCB` (Sky.hlsl)
**HLSL File:** [package/Shaders/Sky.hlsl:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Sky.hlsl#L177)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.49   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.34   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.31   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.30   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.29   |
</details>

---

## HLSL `PerTechnique` (Utility.hlsl)
**HLSL File:** [package/Shaders/Utility.hlsl:314](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L314)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 5
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                     File                                                                     |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |                     [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                     |  12  |   0.51   |
|    BlurCB    |[src/Features/SubsurfaceScattering.h:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L40)|   5  |   0.32   |
| SkylightingCB|         [src/Features/Skylighting.h:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L43)         |   7  |   0.30   |
|  RaymarchCB  |  [src/Features/ScreenSpaceShadows.h:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L29)  |  11  |   0.28   |
|   PerFrame   |      [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)      |   4  |   0.26   |
</details>

---

## HLSL `PerMaterial` (Utility.hlsl)
**HLSL File:** [package/Shaders/Utility.hlsl:323](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L323)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                     File                                                                     |Fields|Similarity|
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|       PermutationCB       |                       [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                       |   4  |   0.41   |
|         fileAction        |                 [src/ShaderCache.h:712](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/ShaderCache.h#L712)                 |   5  |   0.40   |
|      GlintParameters      |                       [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                       |   5  |   0.36   |
|SpecularMapFilterSettingsCB|     [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)     |   1  |   0.36   |
|           Kernel          |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.36   |
</details>

---

## HLSL `PerGeometry` (Utility.hlsl)
**HLSL File:** [package/Shaders/Utility.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L100)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 8
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.45   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.24   |
|    SSGICB    | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.22   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.22   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.19   |
</details>

---

## HLSL `AlphaTestRefCB` (Utility.hlsl)
**HLSL File:** [package/Shaders/Utility.hlsl:361](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Utility.hlsl#L361)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name       |                                                                             File                                                                             |Fields|Similarity|
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          PixelData         |           [src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)           |   1  |   0.49   |
|VolumetricLightingDescriptor|                     [src/Features/SkySync.h:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L54)                     |   1  |   0.34   |
|         PerGeometry        |                             [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                             |  12  |   0.31   |
|         BuiltInMenu        |                              [src/Menu.cpp:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Menu.cpp#L353)                              |   1  |   0.30   |
|       GradientConfig       |[src/Features/LightLimitFIx/ParticleLights.h:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFIx/ParticleLights.h#L21)|   1  |   0.29   |
</details>

---

## HLSL `PerTechnique` (Water.hlsl)
**HLSL File:** [package/Shaders/Water.hlsl:330](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L330)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 8
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                               File                                                               |Fields|Similarity|
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|     PerFrame    |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.30   |
|   FrameBuffer   |            [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)            |  15  |   0.26   |
|   PerGeometry   |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.25   |
| LightBuildingCB | [src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64) |   3  |   0.24   |
|StrictLightDataCB| [src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89) |  11  |   0.24   |
</details>

---

## HLSL `PerMaterial` (Water.hlsl)
**HLSL File:** [package/Shaders/Water.hlsl:347](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L347)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 14
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                               File                                                               |Fields|Similarity|
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerGeometry   |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.36   |
|     PerFrame    |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.28   |
|   SharedDataCB  |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.22   |
|StrictLightDataCB| [src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89) |  11  |   0.20   |
|      SSGICB     | [src/Features/ScreenSpaceGI.h:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceGI.h#L77) |  28  |   0.20   |
</details>

---

## HLSL `PerGeometry` (Water.hlsl)
**HLSL File:** [package/Shaders/Water.hlsl:365](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L365)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 8
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                 File                                                                 |Fields|Similarity|
|--------------|--------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |                 [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)                 |  12  |   0.38   |
|   PerFrame   |  [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)  |   2  |   0.27   |
| SharedDataCB |                   [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                   |  13  |   0.26   |
|   PerFrame   |  [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)  |  30  |   0.20   |
|  VertexColor |[src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)|   1  |   0.18   |
</details>

---

## HLSL `PerFrame` (FrameBuffer.hlsli)
**HLSL File:** [package/Shaders/Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/FrameBuffer.hlsli#L7)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 28
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.43   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.33   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.32   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|   6  |   0.32   |
|   PerFrame   | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.32   |
</details>

---

## HLSL `PerShader` (Permutation.hlsli)
**HLSL File:** [package/Shaders/Common/Permutation.hlsli:77](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Permutation.hlsli#L77)

**C++**: `PermutationCB`
**C++ File:** [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)

**Match Score:** 0.81

<details>
<summary>0 Field Differences</summary>

|HLSL Type|      HLSL Field      |C++ Type|       C++ Field      |
|---------|----------------------|--------|----------------------|
|   uint  |VertexShaderDescriptor|  uint  |VertexShaderDescriptor|
|   uint  | PixelShaderDescriptor|  uint  | PixelShaderDescriptor|
|   uint  | ExtraShaderDescriptor|  uint  | ExtraShaderDescriptor|
|   uint  |ExtraFeatureDescriptor|  uint  |ExtraFeatureDescriptor|
</details>

### Summary:
- Exact Field Matches: 4
- High Similarity Field Matches: 0
- Total HLSL Fields: 4
- Total C++ Fields: 4
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                     File                                                                     |Fields|Similarity|
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|       PermutationCB       |                       [src/State.h:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L152)                       |   4  |   0.81   |
|        VertexColor        |    [src/Features/LightLimitFix.cpp:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.cpp#L457)    |   1  |   0.32   |
|           Kernel          |[src/Features/SubsurfaceScattering.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L35)|   1  |   0.32   |
|SpecularMapFilterSettingsCB|     [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)     |   1  |   0.28   |
|          PerFrame         |       [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)       |   4  |   0.28   |
</details>

---

## HLSL `SharedData` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L11)

**C++**: `SharedDataCB`
**C++ File:** [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)

**Match Score:** 0.87

<details open>
<summary>5 Field Differences</summary>

|        HLSL Type        |      HLSL Field      |              C++ Type              |       C++ Field      |
|-------------------------|----------------------|------------------------------------|----------------------|
|          float4         |     WaterData[25]    |               float4               |     WaterData[25]    |
|<ins>**_float3x4_**</ins>|  DirectionalAmbient  |<ins>**_DirectX::XMFLOAT3X4_**</ins>|  DirectionalAmbient  |
|          float4         |   DirLightDirection  |               float4               |   DirLightDirection  |
|          float4         |     DirLightColor    |               float4               |     DirLightColor    |
|          float4         |      CameraData      |               float4               |      CameraData      |
|          float4         |       BufferDim      |               float4               |       BufferDim      |
|          float          |         Timer        |                float               |         Timer        |
|           uint          |      FrameCount      |                uint                |      FrameCount      |
|           uint          |FrameCountAlwaysActive|                uint                |FrameCountAlwaysActive|
|  <ins>**_bool_**</ins>  |      InInterior      |        <ins>**_uint_**</ins>       |      InInterior      |
|  <ins>**_bool_**</ins>  |       InMapMenu      |        <ins>**_uint_**</ins>       |       InMapMenu      |
|  <ins>**_bool_**</ins>  |        HideSky       |        <ins>**_uint_**</ins>       |        HideSky       |
|          float          |        MipBias       |                float               |        MipBias       |
|                         |                      |       <ins>**_float_**</ins>       | <ins>**_pad0_**</ins>|
</details>

### Summary:
- Exact Field Matches: 9
- High Similarity Field Matches: 0
- Total HLSL Fields: 13
- Total C++ Fields: 13
- Field Name Differences: 1
- Field Type Differences: 5

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                                                File                                                                                |Fields|Similarity|
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   SharedDataCB  |                                  [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                                  |  13  |   0.92   |
|    LightData    |                  [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)                  |   9  |   0.25   |
|StrictLightDataCB|                  [src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89)                  |  11  |   0.22   |
|    LightData    |                  [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)                  |   9  |   0.20   |
|   DispatchData  |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L39)|   2  |   0.19   |
</details>


## Composite Buffer: FeatureData

### HLSL `GrassLightingSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L28)

**C++**: `Settings`
**C++ File:** [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)

**Match Score:** 0.92

<details open>
<summary>2 Field Differences</summary>

|       HLSL Type       |         HLSL Field         |       C++ Type      |          C++ Field         |
|-----------------------|----------------------------|---------------------|----------------------------|
|         float         |         Glossiness         |        float        |         Glossiness         |
|         float         |      SpecularStrength      |        float        |      SpecularStrength      |
|         float         | SubsurfaceScatteringAmount |        float        | SubsurfaceScatteringAmount |
| <ins>**_bool_**</ins> |OverrideComplexGrassSettings|<ins>**_uint_**</ins>|OverrideComplexGrassSettings|
|         float         |    BasicGrassBrightness    |        float        |    BasicGrassBrightness    |
|<ins>**_float3_**</ins>|    <ins>**_pad0_**</ins>   |<ins>**_uint_**</ins>|   <ins>**_pad[3]_**</ins>  |
</details>

#### Summary:
- Exact Field Matches: 4
- High Similarity Field Matches: 0
- Total HLSL Fields: 5
- Total C++ Fields: 5
- Field Name Differences: 1
- Field Type Differences: 1

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   |    [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)    |   5  |   0.92   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.52   |
|   Settings   | [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20) |   7  |   0.52   |
|   Settings   |              [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)              |   5  |   0.51   |
|   Settings   |     [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)     |  11  |   0.50   |
</details>

### HLSL `CPMSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L39)

**No matching C++ struct found**

#### Summary:
- Total HLSL Fields: 7
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   | [src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18) |   7  |   0.79   |
|   Settings   |  [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20)  |   7  |   0.53   |
|   Settings   |     [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)     |   5  |   0.51   |
|   Settings   |               [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)               |   5  |   0.51   |
| BendSettings |[src/Features/ScreenSpaceShadows.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L17)|   5  |   0.48   |
</details>

### HLSL `CubemapCreatorSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L51)

**No matching C++ struct found**

#### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   |     [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)     |  11  |   0.70   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.68   |
|   Settings   | [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20) |   7  |   0.66   |
|   Settings   |              [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)              |   5  |   0.62   |
|   Settings   |     [src/Features/CloudShadows.h:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/CloudShadows.h#L12)     |   1  |   0.60   |
</details>

### HLSL `TerraOccSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L59)

**C++**: `PerFrame`
**C++ File:** [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)

**Match Score:** 0.77

<details open>
<summary>1 Field Differences</summary>

|      HLSL Type      |     HLSL Field    |       C++ Type      |     C++ Field     |
|---------------------|-------------------|---------------------|-------------------|
|<ins>**_bool_**</ins>|EnableTerrainShadow|<ins>**_uint_**</ins>|EnableTerrainShadow|
|        float3       |       Scale       |        float3       |       Scale       |
|        float2       |       ZRange      |        float2       |       ZRange      |
|        float2       |       Offset      |        float2       |       Offset      |
</details>

#### Summary:
- Exact Field Matches: 3
- High Similarity Field Matches: 0
- Total HLSL Fields: 4
- Total C++ Fields: 4
- Field Name Differences: 0
- Field Type Differences: 1

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |   [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)   |   4  |   0.77   |
|   Settings   |              [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)              |   5  |   0.51   |
|   Settings   |                 [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                 |   8  |   0.49   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.49   |
|   Settings   |    [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)    |   5  |   0.46   |
</details>

### HLSL `LightLimitFixSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L67)

**C++**: `PerFrame`
**C++ File:** [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)

**Match Score:** 0.63

<details open>
<summary>2 Field Differences</summary>

|       HLSL Type      |         HLSL Field         |       C++ Type       |           C++ Field           |
|----------------------|----------------------------|----------------------|-------------------------------|
|         uint         |    EnableContactShadows    |         uint         |      EnableContactShadows     |
|         uint         |  EnableLightsVisualisation |         uint         |   EnableLightsVisualisation   |
|         uint         |   LightsVisualisationMode  |         uint         |    LightsVisualisationMode    |
|<ins>**_float_**</ins>| <ins>**_LightsFar_**</ins> |                      |                               |
|                      |                            |<ins>**_float_**</ins>|     <ins>**_pad0_**</ins>     |
|<ins>**_uint4_**</ins>|<ins>**_ClusterSize_**</ins>| <ins>**_uint_**</ins>|<ins>**_ClusterSize[4]_**</ins>|
</details>

#### Summary:
- Exact Field Matches: 3
- High Similarity Field Matches: 1
- Total HLSL Fields: 5
- Total C++ Fields: 4
- Field Name Differences: 2
- Field Type Differences: 2

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |    [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78)    |   4  |   0.63   |
|   Settings   |   [src/Features/LightLimitFix.h:182](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L182)   |  12  |   0.50   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.49   |
|   Settings   |                 [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                 |   8  |   0.46   |
|   Settings   |    [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)    |   5  |   0.46   |
</details>

### HLSL `WetnessEffectsSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:76](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L76)

**C++**: `PerFrame`
**C++ File:** [src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)

**Match Score:** 0.64

<details open>
<summary>9 Field Differences</summary>

|        HLSL Type        |             HLSL Field             |               C++ Type              |            C++ Field            |
|-------------------------|------------------------------------|-------------------------------------|---------------------------------|
|<ins>**_float4x4_**</ins>|          OcclusionViewProj         |<ins>**_REX::W32::XMFLOAT4X4_**</ins>|        OcclusionViewProj        |
|          float          |                Time                |                float                |               Time              |
|          float          |               Raining              |                float                |             Raining             |
|          float          |               Wetness              |                float                |             Wetness             |
|          float          |            PuddleWetness           |                float                |          PuddleWetness          |
|  <ins>**_bool_**</ins>  |        EnableWetnessEffects        |        <ins>**_uint_**</ins>        |       EnableWetnessEffects      |
|          float          |           MaxRainWetness           |                float                |          MaxRainWetness         |
|          float          |          MaxPuddleWetness          |                float                |         MaxPuddleWetness        |
|          float          |           MaxShoreWetness          |                float                |         MaxShoreWetness         |
|           uint          |             ShoreRange             |                 uint                |            ShoreRange           |
|          float          |            PuddleRadius            |                float                |           PuddleRadius          |
|          float          |           PuddleMaxAngle           |                float                |          PuddleMaxAngle         |
|          float          |          PuddleMinWetness          |                float                |         PuddleMinWetness        |
|          float          |           MinRainWetness           |                float                |          MinRainWetness         |
|          float          |             SkinWetness            |                float                |           SkinWetness           |
|          float          |       WeatherTransitionSpeed       |                float                |      WeatherTransitionSpeed     |
|  <ins>**_bool_**</ins>  |          EnableRaindropFx          |        <ins>**_uint_**</ins>        |         EnableRaindropFx        |
|  <ins>**_bool_**</ins>  |           EnableSplashes           |        <ins>**_uint_**</ins>        |          EnableSplashes         |
|  <ins>**_bool_**</ins>  |            EnableRipples           |        <ins>**_uint_**</ins>        |          EnableRipples          |
|          float          |<ins>**_RaindropGridSizeRcp_**</ins>|                float                |<ins>**_RaindropGridSize_**</ins>|
|          float          |<ins>**_RaindropIntervalRcp_**</ins>|                float                |<ins>**_RaindropInterval_**</ins>|
|          float          |           RaindropChance           |                float                |          RaindropChance         |
|          float          |          SplashesLifetime          |                float                |         SplashesLifetime        |
|          float          |          SplashesStrength          |                float                |         SplashesStrength        |
|          float          |          SplashesMinRadius         |                float                |        SplashesMinRadius        |
|          float          |          SplashesMaxRadius         |                float                |        SplashesMaxRadius        |
|          float          |           RippleStrength           |                float                |          RippleStrength         |
|          float          |            RippleRadius            |                float                |           RippleRadius          |
|          float          |            RippleBreadth           |                float                |          RippleBreadth          |
|          float          | <ins>**_RippleLifetimeRcp_**</ins> |                float                | <ins>**_RippleLifetime_**</ins> |
| <ins>**_float3_**</ins> |        <ins>**_pad0_**</ins>       |        <ins>**_uint_**</ins>        |     <ins>**_pad0[3]_**</ins>    |
</details>

#### Summary:
- Exact Field Matches: 22
- High Similarity Field Matches: 3
- Total HLSL Fields: 30
- Total C++ Fields: 30
- Field Name Differences: 3
- Field Type Differences: 6

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.64   |
|   Settings   |[src/Features/WetnessEffects.h:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L19)|  25  |   0.52   |
|   Settings   |  [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)  |  11  |   0.32   |
|   Settings   |[src/Features/LightLimitFix.h:182](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L182)|  12  |   0.31   |
|   Settings   | [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17) |   5  |   0.31   |
</details>

### HLSL `SkylightingSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L120)

**No matching C++ struct found**

#### Summary:
- Total HLSL Fields: 7
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                               File                                                               |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
| SkylightingCB |   [src/Features/Skylighting.h:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L43)   |   7  |   0.59   |
|    Settings   |   [src/Features/Skylighting.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L35)   |   4  |   0.41   |
|LightBuildingCB| [src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64) |   3  |   0.40   |
|    Settings   |[src/Features/WetnessEffects.h:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L19)|  25  |   0.39   |
|    Settings   | [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17) |   5  |   0.36   |
</details>

### HLSL `CloudShadowsSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L134)

**C++**: `Settings`
**C++ File:** [src/Features/CloudShadows.h:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/CloudShadows.h#L12)

**Match Score:** 1.10

<details open>
<summary>1 Field Differences</summary>

|       HLSL Type       |      HLSL Field     |       C++ Type       |       C++ Field       |
|-----------------------|---------------------|----------------------|-----------------------|
|         float         |       Opacity       |         float        |        Opacity        |
|<ins>**_float3_**</ins>|<ins>**_pad0_**</ins>|<ins>**_float_**</ins>|<ins>**_pad[3]_**</ins>|
</details>

#### Summary:
- Exact Field Matches: 1
- High Similarity Field Matches: 1
- Total HLSL Fields: 1
- Total C++ Fields: 1
- Field Name Differences: 1
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|       Candidate Name      |                                                                  File                                                                  |Fields|Similarity|
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|          Settings         |     [src/Features/CloudShadows.h:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/CloudShadows.h#L12)     |   1  |   1.10   |
|SpecularMapFilterSettingsCB|  [src/Features/DynamicCubemaps.h:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L26)  |   1  |   0.65   |
|          Settings         |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.64   |
|          Settings         | [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20) |   7  |   0.64   |
|          Settings         |     [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)     |  11  |   0.60   |
</details>

### HLSL `LODBlendingSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L140)

**C++**: `Settings`
**C++ File:** [src/Features/LODBlending.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LODBlending.h#L17)

**Match Score:** 0.91

<details open>
<summary>1 Field Differences</summary>

|      HLSL Type      |        HLSL Field        |       C++ Type      |         C++ Field        |
|---------------------|--------------------------|---------------------|--------------------------|
|        float        |   LODTerrainBrightness   |        float        |   LODTerrainBrightness   |
|        float        |    LODObjectBrightness   |        float        |    LODObjectBrightness   |
|        float        |  LODObjectSnowBrightness |        float        |  LODObjectSnowBrightness |
|<ins>**_bool_**</ins>|DisableTerrainVertexColors|<ins>**_uint_**</ins>|DisableTerrainVertexColors|
</details>

#### Summary:
- Exact Field Matches: 3
- High Similarity Field Matches: 0
- Total HLSL Fields: 4
- Total C++ Fields: 4
- Field Name Differences: 0
- Field Type Differences: 1

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   |       [src/Features/LODBlending.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LODBlending.h#L17)       |   4  |   0.91   |
|   Settings   |      [src/Features/CloudShadows.h:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/CloudShadows.h#L12)      |   1  |   0.46   |
|   Settings   |       [src/Features/Skylighting.h:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L35)       |   4  |   0.46   |
|   Settings   |           [src/Features/SkySync.h:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SkySync.h#L16)           |   3  |   0.41   |
|   Settings   |[src/Features/VolumetricLighting.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/VolumetricLighting.h#L20)|   6  |   0.39   |
</details>

### HLSL `HairSpecularSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:148](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L148)

**C++**: `Settings`
**C++ File:** [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)

**Match Score:** 0.93

<details open>
<summary>4 Field Differences</summary>

|HLSL Type|           HLSL Field          |C++ Type|               C++ Field              |
|---------|-------------------------------|--------|--------------------------------------|
|   uint  |            Enabled            |  uint  |                Enabled               |
|  float  |  <ins>**_Glossiness_**</ins>  |  float |    <ins>**_HairGlossiness_**</ins>   |
|  float  |          SpecularMult         |  float |             SpecularMult             |
|  float  |          DiffuseMult          |  float |              DiffuseMult             |
|   uint  |       EnableTangentShift      |  uint  |          EnableTangentShift          |
|  float  | <ins>**_PrimaryShift_**</ins> |  float | <ins>**_PrimaryTangentShift_**</ins> |
|  float  |<ins>**_SecondaryShift_**</ins>|  float |<ins>**_SecondaryTangentShift_**</ins>|
|  float  |  <ins>**_Saturation_**</ins>  |  float |    <ins>**_HairSaturation_**</ins>   |
|  float  |      SpecularIndirectMult     |  float |         SpecularIndirectMult         |
|  float  |      DiffuseIndirectMult      |  float |          DiffuseIndirectMult         |
|  float  |         BaseColorMult         |  float |             BaseColorMult            |
|  float  |              pad              |  float |                  pad                 |
</details>

#### Summary:
- Exact Field Matches: 8
- High Similarity Field Matches: 2
- Total HLSL Fields: 11
- Total C++ Fields: 11
- Field Name Differences: 4
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   |     [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)     |  11  |   0.93   |
|   Settings   |   [src/Features/LightLimitFix.h:182](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L182)   |  12  |   0.48   |
|   Settings   |              [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)              |   5  |   0.48   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.46   |
|   Settings   |    [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)    |   5  |   0.46   |
</details>

### HLSL `TerrainVariationSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:164](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L164)

**C++**: `Settings`
**C++ File:** [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20)

**Match Score:** 0.96

<details open>
<summary>1 Field Differences</summary>

|      HLSL Type      |       HLSL Field       |       C++ Type      |        C++ Field       |
|---------------------|------------------------|---------------------|------------------------|
|<ins>**_bool_**</ins>|     enableTilingFix    |<ins>**_uint_**</ins>|     enableTilingFix    |
|        float        |      startDistance     |        float        |      startDistance     |
|        float        |       maxDistance      |        float        |       maxDistance      |
|        float        |    invDistanceRange    |        float        |    invDistanceRange    |
|        float        |heightCompensationFactor|        float        |heightCompensationFactor|
|        float        |   shadowRayDirFactor   |        float        |   shadowRayDirFactor   |
|         int         |       hashQuality      |         int         |       hashQuality      |
|        float        |           pad          |        float        |           pad          |
</details>

#### Summary:
- Exact Field Matches: 7
- High Similarity Field Matches: 0
- Total HLSL Fields: 7
- Total C++ Fields: 7
- Field Name Differences: 0
- Field Type Differences: 1

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   | [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20) |   7  |   0.96   |
|   Settings   |[src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)|   7  |   0.52   |
|   Settings   |    [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)    |   5  |   0.49   |
|   Settings   |              [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)              |   5  |   0.49   |
|   Settings   |                 [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                 |   8  |   0.46   |
</details>

### HLSL `IBLSettings` (SharedData.hlsli)
**HLSL File:** [package/Shaders/Common/SharedData.hlsli:176](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/SharedData.hlsli#L176)

**C++**: `Settings`
**C++ File:** [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)

**Match Score:** 1.00

<details>
<summary>0 Field Differences</summary>

|       HLSL Type      |          HLSL Field         |       C++ Type      |          C++ Field          |
|----------------------|-----------------------------|---------------------|-----------------------------|
|         uint         |       EnableDiffuseIBL      |         uint        |       EnableDiffuseIBL      |
|         float        |       DiffuseIBLScale       |        float        |       DiffuseIBLScale       |
|         float        |          DALCAmount         |        float        |          DALCAmount         |
|         float        |        IBLSaturation        |        float        |        IBLSaturation        |
|         uint         |SampleUnderHorizonFromDynCube|         uint        |SampleUnderHorizonFromDynCube|
|<ins>**_uint3_**</ins>|     <ins>**_pad_**</ins>    |<ins>**_uint_**</ins>|   <ins>**_pad[3]_**</ins>   |
</details>

#### Summary:
- Exact Field Matches: 5
- High Similarity Field Matches: 1
- Total HLSL Fields: 5
- Total C++ Fields: 5
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   Settings   |               [src/Features/IBL.h:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/IBL.h#L34)               |   5  |   1.00   |
| BendSettings |[src/Features/ScreenSpaceShadows.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L17)|   5  |   0.57   |
|   Settings   |     [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)     |   5  |   0.55   |
|   Settings   | [src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18) |   7  |   0.51   |
|   Settings   |  [src/Features/TerrainVariation.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainVariation.h#L20)  |   7  |   0.51   |
</details>

---

## HLSL `PreviousBonesBuffer` (Skinned.hlsli)
**HLSL File:** [package/Shaders/Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Skinned.hlsli#L4)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                  File                                                                  |Fields|Similarity|
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PixelData   |[src/Features/DynamicCubemaps.cpp:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.cpp#L68)|   1  |   0.24   |
|  FrameBuffer  |               [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)               |  15  |   0.23   |
|  BufferUnion  |      [src/ShaderTools/BSShader.h:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/ShaderTools/BSShader.h#L46)      |   3  |   0.17   |
|UpdateCubemapCB|  [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)  |   1  |   0.15   |
|    PerFrame   |   [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)   |   2  |   0.15   |
</details>

---

## HLSL `BonesBuffer` (Skinned.hlsli)
**HLSL File:** [package/Shaders/Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Skinned.hlsli#L9)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 1
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|---------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  FrameBuffer  |                [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)                |  15  |   0.27   |
|  BufferUnion  |       [src/ShaderTools/BSShader.h:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/ShaderTools/BSShader.h#L46)       |   3  |   0.23   |
|  BendSettings |[src/Features/ScreenSpaceShadows.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L17)|   5  |   0.15   |
|    PerFrame   |    [src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)    |   2  |   0.14   |
|GlintParameters|                     [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                     |   5  |   0.13   |
</details>

---

## HLSL `VRValues` (VR.hlsli)
**HLSL File:** [package/Shaders/Common/VR.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/VR.hlsli#L12)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.32   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.31   |
|   Settings   |  [src/Features/HairSpecular.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/HairSpecular.h#L23)  |  11  |   0.30   |
|ShadowUpdateCB|[src/Features/TerrainShadows.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L38)|   6  |   0.28   |
|   Settings   |[src/Features/LightLimitFix.h:182](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L182)|  12  |   0.28   |
</details>

---

## HLSL `DisplacementParams` (ExtendedMaterials.hlsli)
**HLSL File:** [features/Extended Materials/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Extended%20Materials/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli#L12)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                                File                                                                                |Fields|Similarity|
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    PerFrame   |                 [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)                 |   4  |   0.37   |
|GlintParameters|                                  [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                                  |   5  |   0.32   |
|  DispatchData |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L39)|   2  |   0.32   |
|UpdateCubemapCB|                [src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)                |   1  |   0.31   |
|  GameSetting  |                       [src/Utils/GameSetting.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Utils/GameSetting.h#L18)                       |   3  |   0.31   |
</details>

---

## HLSL `ClusterAABB` (Common.hlsli)
**HLSL File:** [features/Light Limit Fix/Shaders/LightLimitFix/Common.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/Common.hlsli#L21)

**C++**: `ClusterAABB`
**C++ File:** [src/Features/LightLimitFix.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L51)

**Match Score:** 1.00

<details>
<summary>0 Field Differences</summary>

|HLSL Type|HLSL Field|C++ Type|C++ Field|
|---------|----------|--------|---------|
|  float4 | minPoint | float4 | minPoint|
|  float4 | maxPoint | float4 | maxPoint|
</details>

### Summary:
- Exact Field Matches: 2
- High Similarity Field Matches: 0
- Total HLSL Fields: 2
- Total C++ Fields: 2
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                               File                                                               |Fields|Similarity|
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   ClusterAABB   | [src/Features/LightLimitFix.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L51) |   2  |   1.10   |
|  CollisionData  |[src/Features/GrassCollision.h:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L23)|   1  |   0.38   |
|     PerFrame    | [src/Features/LightLimitFix.h:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L78) |   4  |   0.33   |
|     PerFrame    |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.33   |
|HeightMapMetadata|[src/Features/TerrainShadows.h:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L27)|   5  |   0.32   |
</details>

---

## HLSL `Light` (Common.hlsli)
**HLSL File:** [features/Light Limit Fix/Shaders/LightLimitFix/Common.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/Common.hlsli#L34)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 9
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                              File                                                              |Fields|Similarity|
|-----------------|--------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    LightData    |[src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)|   9  |   0.74   |
|    LightData    |[src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)|   9  |   0.66   |
|StrictLightDataCB|[src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89)|  11  |   0.64   |
| LightBuildingCB |[src/Features/LightLimitFix.h:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L64)|   3  |   0.44   |
|  SkylightingCB  |  [src/Features/Skylighting.h:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/Skylighting.h#L43)  |   7  |   0.41   |
</details>

---

## HLSL `LightGrid` (Common.hlsli)
**HLSL File:** [features/Light Limit Fix/Shaders/LightLimitFix/Common.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Light%20Limit%20Fix/Shaders/LightLimitFix/Common.hlsli#L27)

**C++**: `LightGrid`
**C++ File:** [src/Features/LightLimitFix.h:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L57)

**Match Score:** 1.10

<details>
<summary>0 Field Differences</summary>

|HLSL Type|HLSL Field|C++ Type| C++ Field|
|---------|----------|--------|----------|
|   uint  |  offset  |  uint  |  offset  |
|   uint  |lightCount|  uint  |lightCount|
|   uint  |  pad0[2] |  uint  |  pad0[2] |
</details>

### Summary:
- Exact Field Matches: 3
- High Similarity Field Matches: 0
- Total HLSL Fields: 2
- Total C++ Fields: 2
- Field Name Differences: 0
- Field Type Differences: 0

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name|                                                                File                                                                |Fields|Similarity|
|---------------|------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   LightGrid   |  [src/Features/LightLimitFix.h:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L57)  |   2  |   1.21   |
| LightCullingCB|  [src/Features/LightLimitFix.h:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L72)  |   1  |   0.72   |
|  PositionOpt  |  [src/Features/LightLimitFix.h:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L32)  |   1  |   0.49   |
|   LightData   |  [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38)  |   9  |   0.44   |
|UpdateCubemapCB|[src/Features/DynamicCubemaps.h:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/DynamicCubemaps.h#L41)|   1  |   0.40   |
</details>

---

## HLSL `StochasticOffsets` (TerrainVariation.hlsli)
**HLSL File:** [features/Terrain Variation/Shaders/TerrainVariation/TerrainVariation.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/features/Terrain%20Variation/Shaders/TerrainVariation/TerrainVariation.hlsli#L12)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                                   File                                                                   |Fields|Similarity|
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|   PerFrame   |    [src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)    |   4  |   0.34   |
|   Settings   |[src/Features/VolumetricLighting.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/VolumetricLighting.h#L20)|  10  |   0.31   |
|   Settings   |                  [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                  |   8  |   0.27   |
|   Settings   | [src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18) |   7  |   0.27   |
|   Settings   |     [src/Features/GrassLighting.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassLighting.h#L17)     |   5  |   0.27   |
</details>

---

## HLSL `PerGeometry` (CopyShadowDataCS.hlsl)
**HLSL File:** [package/Shaders/CopyShadowDataCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/CopyShadowDataCS.hlsl#L2)

**C++**: `PerGeometry`
**C++ File:** [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)

**Match Score:** 0.80

<details open>
<summary>3 Field Differences</summary>

|        HLSL Type        |       HLSL Field       |              C++ Type              |        C++ Field       |
|-------------------------|------------------------|------------------------------------|------------------------|
|          float4         |       VPOSOffset       |               float4               |       VPOSOffset       |
|          float4         |    ShadowSampleParam   |               float4               |    ShadowSampleParam   |
|          float4         |    EndSplitDistances   |               float4               |    EndSplitDistances   |
|          float4         |   StartSplitDistances  |               float4               |   StartSplitDistances  |
|          float4         |  FocusShadowFadeParam  |               float4               |  FocusShadowFadeParam  |
|          float4         |       DebugColor       |               float4               |       DebugColor       |
|          float4         |      PropertyColor     |               float4               |      PropertyColor     |
|          float4         |      AlphaTestRef      |               float4               |      AlphaTestRef      |
|          float4         |    ShadowLightParam    |               float4               |    ShadowLightParam    |
|<ins>**_float4x3_**</ins>|  FocusShadowMapProj[4] |<ins>**_DirectX::XMFLOAT4X3_**</ins>|  FocusShadowMapProj[4] |
|<ins>**_float4x3_**</ins>|    ShadowMapProj[6]    |<ins>**_DirectX::XMFLOAT4X3_**</ins>|    ShadowMapProj[6]    |
|<ins>**_float4x4_**</ins>|CameraViewProjInverse[2]|<ins>**_DirectX::XMFLOAT4X3_**</ins>|CameraViewProjInverse[2]|
</details>

### Summary:
- Exact Field Matches: 9
- High Similarity Field Matches: 0
- Total HLSL Fields: 12
- Total C++ Fields: 12
- Field Name Differences: 0
- Field Type Differences: 3

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.84   |
|   PerFrame   |[src/Features/GrassCollision.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/GrassCollision.h#L28)|   2  |   0.30   |
|   PerFrame   |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.19   |
|   PerFrame   |[src/Features/TerrainShadows.h:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L51)|   4  |   0.19   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.19   |
</details>

---

## HLSL `DiffuseOutput` (Water.hlsl)
**HLSL File:** [package/Shaders/Water.hlsl:663](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Water.hlsl#L663)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 4
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

| Candidate Name |                                                                              File                                                                              |Fields|Similarity|
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|DiffusionProfile|         [src/Features/SubsurfaceScattering.h:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/SubsurfaceScattering.h#L15)         |   4  |   0.34   |
|  FrustumSplit  |[src/EngineFixes/ShadowmapCascadeCullingFix.h:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/EngineFixes/ShadowmapCascadeCullingFix.h#L15)|   2  |   0.32   |
|  BendSettings  |           [src/Features/ScreenSpaceShadows.h:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows.h#L17)           |   5  |   0.32   |
|    Settings    |                             [src/Upscaling.h:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Upscaling.h#L28)                             |   8  |   0.31   |
|    Settings    |            [src/Features/ExtendedMaterials.h:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ExtendedMaterials.h#L18)            |   7  |   0.31   |
</details>

---

## HLSL `SurfaceProperties` (PBR.hlsli)
**HLSL File:** [package/Shaders/Common/PBR.hlsli:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/PBR.hlsli#L58)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 19
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                               File                                                               |Fields|Similarity|
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|     PerFrame    |[src/Features/WetnessEffects.h:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L50)|  30  |   0.28   |
|     Settings    |[src/Features/WetnessEffects.h:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/WetnessEffects.h#L19)|  25  |   0.28   |
|   FrameBuffer   |            [src/Streamline.h:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Streamline.h#L100)            |  15  |   0.28   |
|StrictLightDataCB| [src/Features/LightLimitFix.h:89](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L89) |  11  |   0.22   |
|   PerGeometry   |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.21   |
</details>

---

## HLSL `LightProperties` (PBR.hlsli)
**HLSL File:** [package/Shaders/Common/PBR.hlsli:116](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/PBR.hlsli#L116)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 2
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|  Candidate Name |                                                                   File                                                                   |Fields|Similarity|
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|    LightGrid    |     [src/Features/LightLimitFix.h:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L57)     |   2  |   0.44   |
|  LightCullingCB |     [src/Features/LightLimitFix.h:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L72)     |   1  |   0.40   |
| GlintParameters |                     [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                     |   5  |   0.39   |
|     Settings    |[src/Features/VolumetricLighting.h:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/VolumetricLighting.h#L20)|   6  |   0.35   |
|HeightMapMetadata|    [src/Features/TerrainShadows.h:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L27)    |   5  |   0.33   |
</details>

---

## HLSL `ShadowData` (ShadowSampling.hlsli)
**HLSL File:** [package/Shaders/Common/ShadowSampling.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/ShadowSampling.hlsli#L13)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 12
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|Candidate Name|                                                               File                                                               |Fields|Similarity|
|--------------|----------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  PerGeometry |               [src/Deferred.h:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Deferred.h#L60)               |  12  |   0.56   |
| SharedDataCB |                 [src/State.h:162](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/State.h#L162)                 |  13  |   0.35   |
|ShadowUpdateCB|[src/Features/TerrainShadows.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/TerrainShadows.h#L38)|   6  |   0.24   |
|   LightData  | [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38) |   9  |   0.20   |
|   LightData  | [src/Features/LightLimitFix.h:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L38) |   9  |   0.20   |
</details>

---

## HLSL `GlintCachedVars` (Glints2023.hlsli)
**HLSL File:** [package/Shaders/Common/Glints/Glints2023.hlsli:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/package/Shaders/Common/Glints/Glints2023.hlsli#L215)

**No matching C++ struct found**

### Summary:
- Total HLSL Fields: 3
- Status: Unmatched

<details>
<summary>Top 5 of 70 Candidates Reviewed</summary>

|   Candidate Name  |                                                                                File                                                                                |Fields|Similarity|
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|----------|
|  GlintParameters  |                                  [src/TruePBR.h:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/TruePBR.h#L4)                                  |   5  |   0.38   |
|CachedParticleLight|                  [src/Features/LightLimitFix.h:99](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L99)                  |   3  |   0.35   |
|   LightCullingCB  |                  [src/Features/LightLimitFix.h:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L72)                  |   1  |   0.34   |
|     LightGrid     |                  [src/Features/LightLimitFix.h:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/LightLimitFix.h#L57)                  |   2  |   0.34   |
|    DispatchData   |[src/Features/ScreenSpaceShadows/bend_sss_cpu.h:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Features/ScreenSpaceShadows/bend_sss_cpu.h#L39)|   2  |   0.32   |
</details>

