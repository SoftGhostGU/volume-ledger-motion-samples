# Volume Ledger / Three Spatial Motion Studies

Three original evaluation pairs for “Other Engineering Formats” batch 009. The native project is editable JavaScript ES modules with a Three.js scene graph, named meshes, materials, an orthographic camera rig and timed transform curves. The shared CPU projector draws depth-sorted polygon faces for a stylized graphic look, rather than physically based lighting. No WebGL, plug-ins, stock media or paid tools are required.

![Decoded video frames](Volume-Ledger-Contact-Sheet.jpg)

[Download the complete evaluation ZIP](https://github.com/SoftGhostGU/volume-ledger-motion-samples/releases/tag/demo-v1)

| ID | Native scene | Choreography | Length | Frames |
| --- | --- | --- | ---: | ---: |
| sample_049701 | Pallet Ballet | Animated descent, intermediate placement, and ordered stacks | 15 s | 360 |
| sample_049702 | Dune Register | A changing elevation field and a timed camera sweep | 35 s | 840 |
| sample_049703 | Echo Assembly | Three ring layers assemble, counterturn, and resolve | 63 s | 1512 |

**Inspect:** From the extracted bundle root, run `python3 -m http.server 8000 --bind 127.0.0.1`. Open the pair's `data/sample_049701/project/preview.html` under that local address (substitute the pair ID as needed). Play or drag the integer frame slider. The project loads only local files; a local server is necessary for browser modules. Edit `scene.mjs` to change mesh dimensions, colors, knots, staging or the camera.

**Reproduce:** With Node.js 22+ and FFmpeg on PATH, run `npm ci` in the bundle root. Then `node data/sample_049701/project/render.mjs pallet Pallet-Ballet.mp4`. Keys are `pallet`, `dune`, and `echo`, respectively. Each render samples the same composition at exactly frame / 24 seconds and is a silent 1920 × 1080 H.264 MP4. Run `python3 validate.py` for native source checks, path checks, exact decoded frame counts and error-free full decode.

**Rights:** The geometry arrangements, timing, graphics and palettes are original. Three.js is bundled under its MIT notice, rendering uses MIT-licensed @napi-rs/canvas, and unmodified DejaVu fonts retain their redistribution notices. No images, stock footage or datasets are embedded. This is the evaluation package, not the 150-pair production delivery; original artwork rights and AI-training usage will be confirmed in the contract.
