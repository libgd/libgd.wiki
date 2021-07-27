# Introduction

# APIs

# Implementation status

Current APIs status 

| API Group     | Name | Status |
| ------------- | ------------- | ------------- |
| Core  |  | |
|   | gdContextCreate | Done |
|   | gdContextDestroy | Done |
|   | gdContextClip | Done |
|   | gdContextClipPreserve | Done |
|   | gdContextSetDash | In Progress |
|   | gdContextGetDash | In Progress |
|   | gdContextGetDashCount | In Progress |
|   | gdContextSetLineWidth | Done |
|   | gdContextSetLineCap | Done |
|   | gdContextSetLineJoin | Done |
|   | gdContextSave | TBD |
|   | gdContextRestore | TBD |
|  Paint | | |
|   | gdContextSetSourceRgba | Done |
|   | gdContextSetSourceRgb | Done |
|   | gdContextSetFillRule| Done |
|   | gdContextStrokePreserve| Done |
|   | gdContextFillPreserve | Done |
|   | gdContextFill| Done |
|   | gdContextSetSource| Done |
|   | gdContextPaint| Done |
|   | gdContextSetSourceSurface| done |
|   | tensor mesh/pattern | TBD |
|  Gradient | | TBD |
|  Pattern | | |
|  | gdPathPatternCreate| Done |
|  | gdPathPatternDestroy| Done |
|  | gdPathPatternSetExtend| Done |
|  | gdPathPatternSetMatrix| Done |
|  | gdContextSetSource| Done |
|  | gdPaintCreateFromPattern| Done |
| Path | | |
|  | gdContextNewPath | Done |
|  | gdContextMoveTo | Done |
|  | gdContextLineTo | Done |
|  | gdContextRelLineTo | Done |
|  | gdContextCurveTo | Done |
|  | gdContextRelCurveTo | Done |
|  | gdContextArc | Done |
|  | gdContextNegativeArc | Done |
|  | gdContextClosePath| Done |
| Transform | | |
|  | gdContextScale | Done |
|  | gdContextTranslate | Done |
|  | gdContextRotate | Done |
|  | gdContextTransform | Done|

# TODOS

* Remove the intermediate format for paths and directly rely on FT Stroker
* Refactor FT Stroker and Raster to be tighter integrated with GD
* Once refactored, dashes and other advanced features can be implemented efficiently
* refactor gd_matrix and share implementation with gd_path_matrix, exact same ops at the end

# Examples

https://github.com/libgd/libgd/blob/features/surface/examples/images/ft2.png

![Text rendered by the GD, using Freetype to handle the font](https://github.com/libgd/libgd/blob/features/surface/examples/images/ft2.png)
[examples/ft2.c](https://github.com/libgd/libgd/blob/features/surface/examples/ft2.c)

![Arc filled with image](https://github.com/libgd/libgd/blob/features/surface/examples/images/path_arcfillimage.png)
[examples/path_arcfillimage.c](https://github.com/libgd/libgd/blob/features/surface/examples/path_arcfillimage.c)


![Pattern with repeat mode](https://github.com/libgd/libgd/blob/features/surface/examples/images/path_pattern.png)
[examples/path_pattern.c](https://github.com/libgd/libgd/blob/features/surface/examples/path_pattern.c)


![Simple path, rotated with Surface source](https://github.com/libgd/libgd/blob/features/surface/examples/images/path_imagesource.png)
[examples/path_imagesource.c](https://github.com/libgd/libgd/blob/features/surface/examples/path_imagesource.c)
