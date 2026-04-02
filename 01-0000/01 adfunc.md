# 1. adfunc module

There are 4 functions in the adfunc module, this is the main module and is dependent on other modules.  
Below are explanations of these functions, with help for their use.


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

<br>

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
This filter was created with the aim of removing scan noise and grain from film scans.  
This wrapper was the first of all. While we were trying to solve the problem as much as possible, we found ourselves faced with a 50+ line wrapper. So we decided to make it public.
A long time passed between this decision and the current release, as we wanted to make sure we'd considered every niche case and had solid presets.  
This wrapper uses multiple denoisers (mc_degrain, bm3d, nlmeans, artcnn_jpeg) whose strength is modulated by numerous masks (all customized by us and usable via the admask module).
Luma and chroma are managed separately, and the transitions can be verified using the masks. In fact, this filter can have two video outputs: one with the selected mask and one with the denoised video.

### Denoise process

default + chroma_masking (step 8 and 9):
1. Generation of the first luma_mask
2. mc_degrain on all planes
3. Generation of the flat_mask
4. Weigthed merge of luma_mask and flat_mask
5. Luma bm3d with mc_degrain used as the source
6. Luma denoise strength modulated by masks
7. Chroma denoise with mc_degrain used as the ref
8. Luma_mask on chroma clip
9. Chroma strength modulated by mask
10. Final clip composed.

### Preset reccomended usage

`scan8mm`: Removing grain and chroma noise from scan of films made before 1970, or badly made after.

`scan16mm`: Removing grain from scan of films badly compressed (like DVD or H264 BD).

`scan35mm`: Removing noise from HQ scan or digital heavy noise.

`scan65mm`: Light denoise useful for digital grain, the major difference between this and digital preset is the usage of mc_degrain.

`digital`: Highly customizable without mc_degrain, the default parameters are only for reference and should be changed on a per-anime basis.

`default`: Something between scan16mm and scan35mm.

### Parameters
- **`clip`**: Input clip can be YUV or RGB. The internal bitdepth is 16bit, but the output will be the same as the input. If you want to skip this process, you should upsample to 16bit the source before calling adenoise.
- **`thsad`**: Parameter that will be passed to mc_degrain, reccomended values are 300-800, higher values will increase the number of blocks denoised. We also added a mfilter to mc_degrain, so if a block isn't touched by mc_degrain averaging, then it will be denoised by bm3d fast.
- **`tr`**: Temporal Radius. For each processed frame, (tr * 2 + 1) frames will be requested for processing of all denoisers (it represents the number of frames before and after the current one that will be analyzed). Reccomended values are 2-3. Higher values will slow down everything.
- **`sigma`**: Strength of the luma bm3d. This value can be much higher than what you usually set with bm3d alone, because the strength will be modulated after by the masks. Reccomended values: 3-6.
- **`luma_mask_weaken`**: Controls how much dark spots should be denoised. Lower values mean stronger overall denoise. As the name says, it's applied to the luma_mask alone. Recommended values: 0.6-0.9.
- **`luma_mask_thr`**: Threshold that determines what is considered bright and what is dark in the luma mask. As the name says, it's applied to the luma_mask alone. Recommended values: 0.15-0.25.
- **`chroma_denoise`**: Denoiser strength and type for chroma. NLMeans/CBM3D/ArtCNN. Reccomended strength values: 0.5-2. If not given, 1.0 is used (or 0.8 for ArtCNN). When using ArtCNN, the strength is a Merge value between the denoised chroma and original chroma for detail retention, only values between 0 and 1 are accepted. Accepted denoiser types: "nlm", "cbm3d", "artcnn". If not given, nlm is used.
- **`precision`**: If True, a flat mask is created to enhance the denoise strenght on flat areas avoiding textured area (95% accuracy). This is strongly recommended for 2D animation, less for 3D.
- **`fast`**: If True, uses a 3x faster version of flatmask (85% accuracy). Default: True.
- **`chroma_masking`**: This apply a luma mask to chroma denoise, if activated, you should be able to increase the chroma denoise strength without losing details.
- **`show_mask`**: 1 = Show the first luma mask, 2 = Show the textured luma mask, 3 = Show the complete luma mask, 4 = Show the Chroma U Plane mask (if chroma_masking = True), 5 = Show the Chroma V Plane mask (if chroma_masking = True). Any other value returns the denoised clip.
- **`luma_over_texture`**: Weight for the luma mask in precision mode. Lower value means more importance to textured areas, higher value means more importance to luma levels. Accepted values: 0.0-1.0.
- **`kwargs_flatmask`**: Additional arguments for flatmask creation. dict values (check hd_flatmask for more info):  
    **sigma1**: This value should be decided based on the details level of the clip and how much grain and noise is present. Usually 1 for really textured clip, 2-3 for a normal clip, 4-5 for a clip with strong noise or grain. By default sigma1 is sigma+1.  
    **texture_strength**: Texture strength for mask (0-inf). Values above 1 decrese the strength of the texture in the mask, lower values increase it. The max value is theoretical infinite, but there is no gain after some point.  
    **edges_strength**: Edges strength for mask (0-1). Basic multiplier for edges strength.

<br>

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
While searching for a deblocker, I came across a repository that hasn't been updated (at least when I checked), so I tried to figure out how it worked and modified it with more modern systems. The most useful change is to change the luma average-based frameeval to a luma mask-based strength mask, like the rest of our filters.

### Parameters
- **`clip`**: Only YUV is supported. The internal bitdepth is 16bit, but the output will be the same as the input. If you want to skip this process, you should upsample to 16bit the source before calling auto_deblock.
- **`planes`**: Planes to process. Defaults to all planes.
- **`sigma`**: Sigma value for dfttest deblock.
- **`tbsize`**: Length of the temporal dimension (i.e. number of frames).
- **`luma_mask_strength`**: Mask strength multiplier. Lower values mean stronger overall deblock.
- **`pre`**: If True, applies a preliminary deblocking with `vsdenoise.deblock_qed`.
- **`mask_type`**: luma_mask type to use. 0 is `admask.luma_mask`, 1 is `admask.luma_mask_man`, 2 is `admask.luma_mask_ping`. They have a different approach.

<br>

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
While studying how antialiasers worked on Vapoursynth, I realized there were no applications for MSAA like in video games or 3D rendering. This technology involves rendering the corners of 3D elements at double or quadruple their native resolution, then downscaling them. We don't have this option for video, but with supersample AI we can simulate it by applying the upscale and downscale results only to the edges of the image, using an edgemask.

### Parameters
- **`clip`**: Input clip can be YUV or Grayscale.
- **`ref`**: Reference clip used to create the edgemask (should be a denoised clip). If None, clip will be used and will be denoised with adenoise.digital to prevent edge detail loss, but remove grain and noise.
- **`mask`**: If True will return the mask used.
- **`edgemask`**: Pre-computed edgemask. If None, it will be computed internally.
- **`sigma`**: Sigma used for edge fixing during antialiasing (remove dirty spots and blocking) only if ref is None.
- **`thr`**: Threshold used for Binarize the clip, only 0-1 value area allowed. If None, no Binarize will be applied.
- **`strength`**: Strength of the final merge between the original clip and the upscaled clip. 0-1 values accepted. If the antialiasing is too strong you can set this to 0.5.
- **`planes`**: Planes to process. Defaults to luma plane (Y).
- **`kwargs`**: Accepts advanced_edgemask arguments. This is used to make fine tuning of the internal edgemask, it's useless if you use edgemask parameter.