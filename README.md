# Ray Tracing + Anti-Aliasing

A ray tracer to handle opaque surfaces with lighting and shadows to realistically render a scene, with supersampling anti-aliasing.

## Results

| Scene | No anti-aliasing | Anti-aliasing (`SAMPLER_VALUE 3`) |
| --- | --- | --- |
| Default | ![Default Scene](raytracing-demo/images/default%20scene%20-%20no%20AA.png) | ![Default Scene with Anti-Aliasing](raytracing-demo/images/default%20scene%20-%20sampler%20value%203%20-%20AA.png) |
| Multiple Spheres | ![Multiple Spheres Scene](raytracing-demo/images/spheres%20-%20no%20AA.png) | ![Multiple Spheres Scene with Anti-Aliasing](raytracing-demo/images/spheres%20-%20sampler%20value%203%20-%20AA.png) |
| Table | ![Table Scene](raytracing-demo/images/table%20scene%20-%20no%20AA.png) | ![Table Scene with Anti-Aliasing](raytracing-demo/images/table%20scene%20-%20sampler%20value%203%20-%20AA.png) |

## Anti-aliasing

Change `#define SAMPLER_VALUE` in `raytracing-demo/raytracing-demo.cpp` to alter the anti-aliasing settings. Higher values take longer to render.

* Default is 3, which implies a 3x3 grid for direct supersampling.
* Setting it to 1 turns anti-aliasing off.

## Running

Windows only (the code uses `windows.h`, GLUT and `fopen_s`). Build `raytracing-demo.sln` in Visual Studio, then run:

```
raytracing-demo.exe <scenefile> [jpegname]
```

* Sample scenes are in `raytracing-demo/`: `default.txt`, `spheres.txt` and `table.txt`.
* Without `jpegname` the render is shown in a window. With it, the render is saved to that JPEG file.
