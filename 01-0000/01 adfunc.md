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
- **`clip`**:
- **`planes`**:
- **`profile`**:
- **`accel`**:
- **`ref`**:
- **`dither`**:
- **`fast`**:
- **`kwargs`**:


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
