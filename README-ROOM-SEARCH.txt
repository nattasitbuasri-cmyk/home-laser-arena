HOME LASER ARENA V0.6 — ROOM SEARCH PROTOTYPE

WHAT CHANGED
- Practice robots are no longer placed in front of the player at round start. Three 3D drones are assigned random bearings around the player.
- Turn the phone around to search. The gyro/compass orientation rotates the 3D view; targets enter the camera view only when the player faces their direction.
- A scanner strength bar gives a broad hint. Aim the crosshair at a visible drone before firing; shots can miss. Destroyed drones respawn at a new hidden bearing.
- On devices without motion-sensor support, dragging the upper camera area rotates the virtual view as a desktop/testing fallback.
- PvP roster selection is now described as a manual confirmation after the seeker visually finds a real person who is hiding. The app does not automatically recognize human bodies yet.

IMPORTANT LIMITATIONS
This is a 360-degree gyro-based search prototype, not full room-mapped AR. It does not track the phone's physical position while walking, detect room surfaces, or occlude virtual objects behind real furniture/walls. For true room-anchored placement and walking/parallax, a native Android ARCore app or a compatible WebXR immersive-ar implementation is needed. Human hide-and-seek currently relies on players physically hiding and the seeker manually selecting the name after seeing them.

SAFETY
Use only in a clear, safe play area. Walk slowly; do not run while looking at the phone. Do not aim at faces or use real lasers.

ONLINE
Firebase configuration is retained from V0.5. Realtime Database rules in the user's project must not remain public for public deployment.
