* F814W
  * The CR Removal was tricky. I tried to find a sweet spot, but what I found ended up leaving some "dead" pixels in the chip gap (from a chunk that was IDed as CR in FLCs, but some CRs got through in the rest of the image.
  * There were only two images so CR removal is tricky.
  * Pixfrac setting chosen made for many pixels in chip gap that have zero weight. Can try a higher setting at the expense of a degraded PSF.
  * Let me know if there is something else you want me to try (more / less aggressive CR removal; higher pixfrac)
* F300X
  * Image is *very* noisy. With only three images, I am not sure there is much I can do, but I **may need try more iterations.**
  * I used a half-size pixfrac (makes for better PSF behavior), but some pixels in chip-gaps have zero weight. Not sure if this is a problem or not. I can increase the pixfrac if needed.
* F665N: No major issues.