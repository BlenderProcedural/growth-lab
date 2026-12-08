# Growth Lab: product page

The product description of **Growth Lab**, a Blender 5.2+ add-on that grows 217 kinds of growth (plants, sea
life, fungi, crystals, networks, patterns, sci-fi, mecha, magic, anime, horror, sweets, festive and art effects).

This repository holds only the description and its media. The add-on itself is sold on Superhive and is not included
here.

- Page: `index.html`, at https://blenderprocedural.github.io/growth-lab/
- `media/`: one silent MP4 loop per growth type (384 x 358, 5.5 s); they load near the screen and play only on it
- `images/p/`: the posters of those loops (the finished growth); `images/library.jpg`: the asset library in Blender
- Built by `tools/site_build.py` in the add-on project. Growth Lab was made with AI; every clip is the add-on's own
  EEVEE render.

## Embedding

Inside an iframe the page scales with the frame's width (the layout is in `rem`, and `1rem` is 1/52 of the frame
width), so its height is a fixed multiple of its width. The `aspect-ratio` style keeps the iframe as tall as the page
at any column width; `height` is only a fallback. Links to other pages open in a new tab, and the page posts its
height to the parent as `{type: "growthlab-height", height}`.

```html
<iframe src="https://blenderprocedural.github.io/growth-lab/" title="Growth Lab" width="100%" height="HEIGHT" frameborder="0"
  style="width:100%;height:auto;aspect-ratio:832/HEIGHT;border:0;display:block"></iframe>
```

`HEIGHT` is the page height at 832 px. Add `?embed=1` to the URL to preview the scaled layout outside an iframe.

## License

All renders, videos, text and code in this repository are © BlenderProcedural. All rights reserved.
