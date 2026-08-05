# Canvas, WebGL, Fonts and Audio

Everything in this group has the same shape: the value a page reads is not a
declared property, it is the output of something actually being rendered - a canvas
drawn, a WebGL context queried, a font measured, an audio buffer processed. That
makes these surfaces higher entropy than a plain property check, and also harder to
spoof convincingly, because the output has to agree with itself and with the
platform the browser claims to be, not just look plausible in isolation.

