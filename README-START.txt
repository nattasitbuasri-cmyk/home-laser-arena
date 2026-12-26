HOME LASER ARENA V0.5 - 3D FIRST PERSON

What is new:
- Three.js procedural low-poly 3D blaster models (Pulse, Ion Rifle, Plasma Cannon)
- First-person forearm/glove + weapon on screen
- Three.js low-poly practice drone with health bar in camera view
- Practice mode works without Firebase
- Online PvP room integration retained (Firebase Realtime Database)
- Fire recoil / muzzle flash / aim toggle / reload / weapon switch
- Low-graphics fallback UI if WebGL/Three.js cannot load
- Updated service worker cache to v05

Deploy:
1. Unzip this archive.
2. Upload the contents of this folder to the ROOT of your existing GitHub repository.
3. Replace index.html, manifest.webmanifest, sw.js and both icons.
4. Keep icons in the icons/ folder.
5. Commit changes, then open the GitHub Pages site with ?v=05 once.

Important:
- The 3D gun and drone are original procedural low-poly models generated from Three.js geometry.
- The drone is currently a screen-space AR-style overlay. It is NOT plane-tracked or anchored to the real floor/walls yet.
- This build loads Three.js from jsDelivr CDN, so internet access is required for 3D rendering. If it fails, a lightweight CSS fallback is shown.
- Firebase Web config remains embedded for the existing project. Multiplayer requires the Firebase Realtime Database to be enabled.
- The database rules shown during setup allowed public read/write. Do not leave that open for public release; add Authentication and restrictive rules before sharing publicly.
- Test camera permissions on HTTPS. Older Android devices may fall back to 2D if WebGL is unavailable.
