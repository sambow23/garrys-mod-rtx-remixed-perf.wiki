### Vanilla
- Map decals do not render
- 2D Skybox has noticable seams and parallax effects.
- 3D skybox does not work at all currently
- Displacement blending is buggy sometimes
- Non-custom rendered entities will cull unless `Entity Anti-Culling` is enabled
- Some render targets do not appear or behave strangely (investigating)
- NPC Eyes do not render as the fixed function rendering fallback no longer exists (investigating)
- Some maps are rasterized and also have vertex explosions.
- Skinned meshes have unstable hashes
- Mesh hashes will not match any other source games, including the [main project](https://github.com/Xenthio/garrys-mod-rtx-remixed), therefore hl2rtx mesh replacements will not work

### Addons
- High vram usage from addons like ARC9 or TFA as they precache textures on map load
- Tactical RP scopes become invisible when using ADS