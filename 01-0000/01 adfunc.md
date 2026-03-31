# 01 adfunc module

## `mini_bm3d`
```py
def mini_BM3D(
    clip: vs.VideoNode,
    planes: PlanesT = [0, 1, 2],
    profile: str = "LC",
    accel: Optional[str] = None,
    ref: Optional[vs.VideoNode] = None,
    dither: Optional[str] = "error_diffusion",
    fast: Optional[bool] = False,
    **kwargs,
) -> vs.VideoNode:
```
### Purpose
This wrapper for BM3D was built to have an easy and straightforward way to make the filterchain work in any condition (with any cpu and gpu), with some added benefits as the CBM3D automatic handling.  
CBM3D is done by downscaling the luma (that would be filtered separately), making it a YUV444 on the native resolution of the chroma.

### Parameters
- **`clip`**: Input clip can be Grayscale, YUV or RGB. The internal bitdepth is 32bit, but the output will be the same as the input.
- **`planes`**: Planes to process. If chroma is included then CBM3D will be activated. Defaults to all planes.
- **`profile`**: Three profiles are built in: "FAST", "LC", "HIGH". Those are the same specified in the docs of BM3DCUDA. The main difference is speed and precision, "LC" stands for Low Complexity, but it's more precise than "fast", it's our defaults because it's an optimal speed/precision balance in our tests. "FLATMASK" is a custom profile not intended for normal denoising.
- **`accel`**: This optional parameter is made for debugging or particular necessities. You can specify which accelerator to use. Accepted values are: "cuda_rtc", "cuda", "hip", "cpu", "auto". CPU option includes an automatic switch to ARM NEON if detected.
- **`ref`**: Reference clip for BM3D, as the clip, it will be converted internally at 32bit.
- **`dither`**: As the clip will be converted back to the original bitdepth, you may want to specify the dithering to apply, accepted values are those from vstools.DitherType. If you want to skip this entire process, you should upsample to 32bit the source before calling mini_bm3d.
- **`fast`**: Exposed parameter to enable/disable CPU+GPU simultaneous denoising. As this is very heavy on pcie bandwidth, it's not reccomended for long filterchains. Make a benchmark with the full chain before setting this to True.
- **`kwargs`**: any accepted value by BM3Dv2 can be injected here.


## `adenoise`
```py
def default(
    clip: vs.VideoNode,
    thsad: int = 500,
    tr: int = 2,
    sigma: float = 6,
    fast: bool = True,
    luma_mask_weaken: float = 0.75,
    luma_mask_thr: float = 0.196,
    chroma_denoise: float | str | tuple[float, str] = [1.0, "nlm"],
    precision: bool = True,
    chroma_masking: bool = False,
    show_mask: int = 0,
    luma_over_texture: float = 0.4,
    kwargs_flatmask: dict = {},
) -> vs.VideoNode:
```
This function must be called through the adenoise class, for example: `adenoise.default(clip)`.

### Purpose


### Parameters
- **`clip`**:
- **`thsad`**:
- **`tr`**:
- **`sigma`**:
- **`luma_mask_weaken`**:
- **`luma_mask_thr`**:
- **`chroma_denoise`**:
- **`precision`**:
- **`chroma_masking`**:
- **`show_mask`**:
- **`luma_over_texture`**:
- **`kwargs_flatmask`**:


## `auto_deblock`
```py
def auto_deblock(
    clip: vs.VideoNode,
    planes: PlanesT = [0, 1, 2],
    sigma: int = 15,
    tbsize: int = 1,
    luma_mask_strength: float = 0.9,
    pre: bool = False,
    mask_type: int = 0,
) -> vs.VideoNode:
```

### Purpose


### Parameters
- **`clip`**:
- **`planes`**:
- **`sigma`**:
- **`tbsize`**:
- **`luma_mask_strength`**:
- **`pre`**:
- **`mask_type`**:

## `msaa2x`
```py
def msaa2x(
    clip: vs.VideoNode,
    ref: Optional[vs.VideoNode] = None,
    mask: bool = False,
    edgemask: Optional[vs.VideoNode] = None,
    sigma: float = 3,
    thr: float = None,
    strength: float = None,
    planes: PlanesT = 0,
    **kwargs,
) -> vs.VideoNode:
```

### Purpose


### Parameters
- **`clip`**:
- **`ref`**:
- **`mask`**:
- **`edgemask`**:
- **`sigma`**:
- **`thr`**:
- **`strength`**:
- **`planes`**:
- **`kwargs`**:
