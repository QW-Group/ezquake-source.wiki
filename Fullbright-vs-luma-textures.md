Quick example of how these are used.

Fullbrights are based on the pixels in the material, from the .bsp
Luma textures are external.

| gl_lumatextures | gl_fb_bmodels | fullbright pixels | luma texture |
|:-------------:|:-------------:|:-----:|:-----:|
| 0 | 0 | ignored | ignored |
| 1 | 0 | ignored | mixed with material, pre-lightmap |
| 0 | 1 | applied after lightmap | ignored |
| 1 | 1 | ignored | added, post-lightmap |

See qqshka's change [here](https://github.com/ezQuake/ezquake-source/commit/ff507d318be11dc92a448b2db65751653e9ef224) for bmodels (maps/ammo etc) and his later change [here](https://github.com/ezQuake/ezquake-source/commit/0c282af564f84949204a9d956a433abc89132c90) for the normal alias models, pointing out "actually its fullbright not luma"