### Vanilla
- Map decals do not render
- 2D Skybox has noticable seams and parallax effects.
- 3D skybox does not work at all currently
- Some render targets (whatever addons that rely on them) do not appear or behave strangely (investigating)
- NPC Eyes do not render as the fixed function rendering fallback no longer exists (investigating)
- Some maps are rasterized and also have vertex explosions.
- Skinned meshes have unstable hashes

### Addons
- High vram usage from addons like ARC9 or TFA as they precache textures on map load
- Tactical RP scopes become invisible when using ADS