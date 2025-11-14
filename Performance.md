# Performance

Performance of the engine is a major concern on embedded devices. Currently,
a moderate animation running on an esp32c3 at 16x16 resolution runs at around
10 FPS.

## Potential Optimizations

There are seveal major performance optimizations that could be applied to the
engine. This section lists them with their benefits and difficulties.

### Per-frame partial evaluation

Benefit: Medium

Difficulty: Medium

For lpscript shader pipeline steps, we could partially evaluate the shaders
once the uniforms are set. This would avoid unnecessary computation for each
pixel.

Additional optimization of the bytecode or even the AST may be possible as
well, such as branch elimination, constant folding, etc.

### Shader masking

Benefit: Medium

Difficulty: Medium

Not all pixels in the textures are sampled by fixtures, and are thusly wasted
computation time.

We could determine which pixels are used and back-propagate a bitmask of used
pixels through the pipeline from the fixtures back through the pipeline steps.

This would allow us to skip computation for pixels that are not used by any
fixtures.

### Native shader compilation

Benefit: High

Difficulty: High

We could compile the shaders natively on the device using a cranelift or similar
compiler. This would greatly increase performace, but would increase complexity
and risk of crashes.

## Potential Mitigations

In addition to improving raw performance of the engine, there are
mitigations that could used to mitigate the impact of performance issues.

### Frame interpolation

Benefit: High (in some cases)

Difficulty: Medium

Linear interpolation between frames could be used to achieve a consistent frame
rate. For some effects, this would have a negligible impact on the quality of
the rendered images, but would greatly increase performance.

For other effects, there would be noticable impact on the quality of the rendered
images, and it might not be appropriate.

It is not likely that we can determine if interpolation is appropriate for an
effect without user input, so this would increase UX complexity.

### Dynamic resolution scaling

Benefit: Medium

Difficulty: Easy

The size of the images used by the rendering pipeline could by dynamically
adjusted based on performance.

This would ensure a consistent frame rate, but would reduce the quality of the
rendered images.
