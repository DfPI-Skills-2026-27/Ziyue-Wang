# Schrödinger’s Cat Delivery

Order a Schrödinger’s cat by choosing five photographic cutouts. Arrange the pieces into a collage, generate a coloured point cloud and explore a waterside landscape at cat-eye height. The landscape uses four CatCam frames arranged in Blender.

## Submission contents

The repository includes the runnable local interface, the cutout catalogue, the hand-tracking model, the exported Blender landscape and two development images.

## Process

1. **From photographs to parts.** I organised cat cutouts into five groups: ears, faces, bodies, limbs and tails. Early torso crops sometimes included a face. Reviewing the outlines mattered because every unwanted fragment would also appear in the final cat.
2. **From cutouts to a collage.** I let visitors choose and reshuffle parts, then drag, rotate and resize their selections. The particular outlines and their arrangement give each cat its shape.
3. **From collage to point cloud.** Early experiments with a volumetric model lost the silhouette I liked in the collage. I kept each sampled point’s position and colour in the front view, and added estimated depth. A visitor can approach a part to read a comment beside the cutout they chose, or pinch and pull nearby particles using the webcam.
4. **From CatCam frames to terrain.** A multi-frame reconstruction of the waterside left gaps around moving grass and reflective water. I chose four views instead: the water margin, reed tunnel, far bank and canopy. The Blender scenes separate foreground vegetation from the ground and distant foliage to create parallax.

![Four grayscale CatCam scenes rendered in Blender](process-images/catcam-views.jpg)

5. **From terrain to a first-person walk.** I arranged the scenes together in Blender. In the website, visitors move through that layout at their own point-cloud cat’s eye height. Indigo shadows, lavender midtones and a pale pink sky connect the landscape to the collage interface.

![First-person test of the assembled CatCam landscape in the browser](process-images/first-person-walk.jpg)

## Local setup

Download all the ZIP files and extract their contents into the same folder. The folder containing index.html should also contain assets/, catalog/ and vendor/.

Install Node.js 20 or later. From this directory run `node serve.mjs` and open <http://127.0.0.1:8092/>. On Windows you can also double-click **Open Cat Delivery.cmd**. The collage, hand tracking and first-person walk run locally without an API key.

## Interaction

1. Choose ears, a face, a body, limbs and a tail. Drag a cutout to move it, Shift-drag to rotate it and scroll to resize it.
2. Select **Generate point cloud**. Enable hand gestures to pinch and pull the particles with your thumb and index finger. Camera access is optional.
3. Select **Explore as your cat**. Walk with W/A/S/D or the arrow keys and drag to look around. Choose **Back to my point cloud** to return.

## Project files

- `index.html`, `design.js`, `style.css`, `design.css` — interface and navigation.
- `poster.js`, `local-art.js` — layered collage and particle preview.
- `cloud-room.js`, `hand-brush.js` — depth-bearing point cloud and local MediaPipe hand tracking.
- `field-walk.js`, `assets/catcam-field.glb` — first-person landscape and the player’s generated cat.
- `catalog/` — local reference crops and catalogue data.
- `vendor/` — bundled Three.js and MediaPipe runtime files and their included licences.
- `serve.mjs` — local web server.
