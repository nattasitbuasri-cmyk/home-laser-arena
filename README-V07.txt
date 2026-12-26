HOME LASER ARENA V0.7 — LANDSCAPE + STABLE TARGETS

Changes
- Landscape-first interface; game requests fullscreen and landscape orientation on start.
- If orientation lock is unavailable, a rotate-your-phone overlay appears while in portrait.
- Hidden robots remain stored at their room-search bearings. The app no longer switches their visibility on/off every animation frame; the 3D camera frustum handles when they are in view.
- Smoothed compass yaw to reduce brief target flicker from noisy sensor readings.
- Added swipe-look fallback when motion sensor readings are not live.
- Preserves camera background, 3D gun/robots, weapon selection, training mode, and Firebase room mode.

Important limits
- This is still a gyroscope/compass-based directional search simulation, not ARCore room mapping. It does not know the actual furniture, walls, or walk-position of the phone. Robots persist at fixed virtual bearings from the starting point; turning away moves them out of the camera view, and turning back should reveal them again.
- Online hide-and-seek does not automatically detect people. Players must physically hide safely and use the app only as a scoring/tagging aid.
- Screen orientation lock depends on browser support and typically needs fullscreen. If it cannot lock, rotate the phone when prompted.
- Three.js loads from jsDelivr, so 3D needs an internet connection.
