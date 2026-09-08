# Canvas, WebGL, Fonts and Audio

<img src="https://github.com/feder-cr/invisible_playwright/releases/download/article-views/guides-canvas-webgl-fonts-audio.png" width="1" height="1" alt="">

Everything in this group has the same shape: the value a page reads is not a
declared property, it is the output of something actually being rendered - a canvas
drawn, a WebGL context queried, a font measured, an audio buffer processed. That
makes these surfaces higher entropy than a plain property check, and also harder to
spoof convincingly, because the output has to agree with itself and with the
platform the browser claims to be, not just look plausible in isolation.

## Canvas and WebGL rendering

- [Canvas fingerprint noise: why per-call randomising fails](canvas-fingerprint-noise) - Per-call noise is flagged as masking when a detector reads twice.
- [Canvas and WebGL fingerprints, identical across OSes](canvas-webgl-cross-platform-consistency) - Intercept readback, not the render, so one seed hashes identically on every OS.
- [Your renderer string says NVIDIA. Your pixels say software.](renderer-string-vs-render) - You can spoof the GPU renderer string, but not the pixels a rasterizer draws.
- [WebGL parameters: the numbers are the same on every GPU](webgl-parameters-are-identical) - ANGLE clamps every card to the same limits, so raising them gets you caught.
- [Firefox WebGL renderer strings: what ANGLE reports](webgl-renderer-strings) - What renderer strings report per platform, and why a software renderer is hardest to explain.
- [WebGL shader precision as a fingerprint surface](webgl-shader-precision-fingerprint) - getShaderPrecisionFormat is a third WebGL fingerprint, hashed apart from parameters and extensions.
- [Is WebGPU a browser fingerprint?](is-webgpu-a-browser-fingerprint) - navigator.gpu exposes a second GPU identity most guides ignore, and it must match WebGL.

- [Why the same canvas draws differently on Windows and Linux](canvas-differs-across-operating-systems) - Why the same canvas call draws different pixels on Windows and on Linux, layer by layer.

## Fonts, emoji and text metrics

- [How to make Linux and macOS report real Windows fonts](bundled-fonts-cross-platform) - Bundle the real font files and read only from them; filtering a list leaves the host underneath.
- [Detecting installed fonts in JavaScript by width](detect-installed-fonts-javascript) - A width-comparison probe tells present from absent, and headless browsers fail it.
- [Emoji fingerprinting: why emoji look the same on any OS](emoji-fingerprinting-cross-platform) - Firefox draws colour emoji from a bundled font, so they look identical everywhere.
- [Why headless browsers render different fonts](headless-fonts-differ) - Headless and headful render differently because of OS font configuration and rasterising.
- [measureText and TextMetrics as a fingerprinting surface](measuretext-textmetrics-fingerprinting) - These leak font and platform data with no prompt; per-glyph noise backfires, so we fixed it differently.

## Audio

- [AudioContext fingerprinting, and why adding noise backfired](audiocontext-fingerprinting) - We shipped the noise defence, measured it, and it made sessions easier to detect.
- [AudioContext sampleRate and latency as a fingerprint](audiocontext-samplerate-latency-fingerprint) - sampleRate, outputLatency and maxChannelCount come from the driver, so a headless server leaks.

