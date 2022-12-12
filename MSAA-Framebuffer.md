The last of the 3 extra framebuffers. It provides multi sampling anti aliasing to everything drawn to it.
# Usage
Call `MSAAFramebuffer.use(int, Runnable);`, where int is the amount of samples to be used for the anti aliasing, and runnable is the action to draw within the buffer. Note that the samples can range between 2 and the max amounts of samples the GPU supports, and have to be a multiple of 2. The max samples can be obtained from `MSAAFramebuffer.MAX_SAMPLES`.
# Quirks
- Using a MSAAFramebuffer from within a MSAAFramebuffer will cause the screen to go white.
- AMD GPUs recently removed this kind of anti aliasing from their drivers, in the "OpenGL performance upgrade" update. Using a MSAA framebuffer while having an AMD gpu will cause the screen to show white rectangles in a seemingly random pattern. No fix is currently known, apart from not using the MSAA framebuffer when the user has an AMD GPU.