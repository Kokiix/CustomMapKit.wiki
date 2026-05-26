### Custom Shaders

Unity only builds shaders for one platform / graphics backend at a time by default (set by `BuildTarget` in the bundle build script). My primary solution to this is to swap for in game shaders, which are always correct, but that obviously won't work for custom shaders. Editing your Unity settings to build for both OpenGL/Vulkan may work (needs confirmation). If you do this, you'll need to take the affected materials out of a `_resources` bundle so the loader doesn't try to swap those.

### Custom Bundle Build Scripts

- Ignore the `shared` bundle
- Call the same method from `BuildFishnet` that the original bundle does