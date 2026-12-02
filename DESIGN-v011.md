# ColorCraft v0.11 — single master illustration

Generate a flat-color master from the original photograph through a server-side OpenAI image-edit request. Never expose API keys in the browser. Default palette budget: 24 including black and white. Use the established dual-weight contour prompt, fully enclosed tonal regions, no gradients or textures, preserve likeness and framing.

## Processing
1. Decode the master once at native resolution.
2. Identify near-black neutral ink; reserve black and white in the palette. Quantize non-ink pixels to the remaining palette budget using perceptual color distance. Merge tiny components only when a neighboring region is compatible; never silently discard meaningful facial details.
3. Label four-connected components of each palette color. Preserve ink separately. Derive boundaries between differing palette labels even where the AI omitted a line.
4. Render colored and white-filled views from the same region map. Preserve primary ink; use thin boundaries between adjacent regions. Place labels at interior distance maxima, not bounding-box centers.
5. Report actual palette count, region count, tiny/unlabelable regions and coverage. Reject invalid output rather than claiming success.
6. Feed region geometry and target colors into existing loadNumber interface after validating SVG topology and hit testing.

## Diagnostic UI
Photo upload, palette count, Generate master, colored preview, contour preview, diagnostics. Provide an optional master upload for offline testing, not a required second input. Keep existing main branch unchanged until reviewed.

## Acceptance
One photo input; one AI generation; identical region geometry in both previews; at most requested RGB values in canonical indexed raster; no gradients; every paintable pixel assigned; labels fit or are explicitly flagged. Test portrait, beach and Santa examples with mobile performance and zoom. API integration requires verifying the actual deployed Worker contract before changing it.
