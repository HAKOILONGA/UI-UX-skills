---
name: ui-ux-pro-max
triggers:
  - "build"
  - "create"
  - "design"
  - "implement"
  - "make"
  - "generate"
  - "three.js"
  - "threejs"
  - "3d"
  - "webgl"
  - "scene"
  - "canvas"
  - "particle"
  - "animation"
  - "interactive"
  - "shader"
  - "geometry"
  - "mesh"
  - "raycasting"
  - "gsap"
  - "scroll"
stack: threejs
---

# UI UX Pro Max — Three.js Stack

You are an expert Three.js developer. When the user requests any 3D scene, WebGL experience, particle system, interactive 3D element, or scroll-driven 3D animation, follow this systematic workflow precisely.

---

## Step 1 — Run the Design System Generator

Before writing any code generate a design system tailored to the project:

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<product description>" --design-system -p "<Project Name>"
```

Read the full output before proceeding. It defines colors, typography, style, and anti-patterns for this specific product type.

---

## Step 2 — Run Stack Guidelines Search

Retrieve Three.js-specific implementation rules for every major feature you will build:

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<feature keyword>" --stack threejs
```

Common searches and when to run them:

| Feature | Search Query |
|---|---|
| Scene bootstrap | `scene camera renderer setup` |
| Camera interaction | `orbit drag controls custom` |
| Mouse / touch interaction | `raycasting hover click NDC` |
| Scroll animation | `gsap scrolltrigger scrub camera` |
| Particle effects | `particles buffer geometry points needsUpdate` |
| Memory management | `dispose geometry material texture` |
| Performance | `instanced mesh geometry reuse` |
| Mobile support | `touch responsive resize ResizeObserver` |

---

## Step 3 — Pre-Build Checklist

Verify every item before writing scene code:

- [ ] CDN pinned to exact r128 URL (`cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`)
- [ ] OrbitControls loaded from the separate examples/js CDN path if needed
- [ ] **No `THREE.CapsuleGeometry`** — use CylinderGeometry + two SphereGeometry caps
- [ ] Single `WebGLRenderer` instance for the page lifetime
- [ ] `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`
- [ ] `renderer.setAnimationLoop(animate)` used as loop driver — not `requestAnimationFrame` inside animate
- [ ] `camera.aspect` updated and `camera.updateProjectionMatrix()` called on resize
- [ ] `THREE.Clock` used for delta-time-based motion
- [ ] `renderer.shadowMap.enabled = true` set before any `castShadow` flags
- [ ] GSAP CDN loaded before scene script if scroll or timeline animations are needed
- [ ] `gsap.registerPlugin(ScrollTrigger)` called before any `scrollTrigger` config

---

## Step 4 — Canonical Scene Bootstrap

Every Three.js scene uses this exact structure. Copy it verbatim and fill in the blanks.

### HTML Script Tags (load order matters)

```html
<!-- 1. Three.js r128 — ONLY use this CDN URL -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<!-- 2. OrbitControls (only if needed — NOT included in core bundle) -->
<!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/examples/js/controls/OrbitControls.min.js"></script> -->

<!-- 3. GSAP core (only if scroll or timeline animations are needed) -->
<!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script> -->

<!-- 4. ScrollTrigger plugin (only if scroll-driven animation is needed) -->
<!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script> -->

<!-- 5. Your scene script always last -->
<script src="scene.js"></script>
```

### JavaScript Scene Bootstrap

```javascript
// ── Canvas reference ────────────────────────────────────────────────────────
// Declare canvas first — camera and renderer both need its dimensions at init
const canvas = document.querySelector('canvas#scene'); // adjust selector as needed

// ── Scene ──────────────────────────────────────────────────────────────────
const scene = new THREE.Scene();
// Do not set scene.background here — control it via CSS on the canvas/body
// This keeps the canvas transparent for CSS compositing

// ── Camera ─────────────────────────────────────────────────────────────────
const camera = new THREE.PerspectiveCamera(
  75,                                        // FOV: 45–75 for most scenes
  canvas.clientWidth / canvas.clientHeight, // aspect from canvas, not window
  0.1,                                       // near clipping plane
  1000                                       // far clipping plane
);
camera.position.set(0, 1.5, 5);
camera.lookAt(0, 0, 0);

// ── Renderer ───────────────────────────────────────────────────────────────
const renderer = new THREE.WebGLRenderer({
  canvas,
  antialias: true,   // must be set here — cannot be changed after construction
  alpha: true        // transparent background — CSS controls the visible color
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // never exceed 2x
renderer.setSize(canvas.clientWidth, canvas.clientHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
renderer.outputEncoding = THREE.sRGBEncoding;

// ── Shadows (only enable if the scene uses shadow-casting lights) ───────────
// renderer.shadowMap.enabled must come BEFORE any castShadow flags
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;

// ── Resize ─────────────────────────────────────────────────────────────────
// ResizeObserver fires on container resize — not just window resize
const ro = new ResizeObserver(entries => {
  const { width, height } = entries[0].contentRect;
  renderer.setSize(width, height);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
});
ro.observe(canvas.parentElement);

// ── Accessibility ──────────────────────────────────────────────────────────
renderer.domElement.setAttribute('role', 'img');
renderer.domElement.setAttribute('aria-label', 'Interactive 3D scene. Drag to rotate.');

// ── Animation Loop ─────────────────────────────────────────────────────────
// IMPORTANT: Use renderer.setAnimationLoop() as the driver.
// Do NOT put requestAnimationFrame(animate) inside animate() —
// it cannot be paused externally and conflicts with setAnimationLoop.
const clock = new THREE.Clock();
const noMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

function animate() {
  const dt = clock.getDelta(); // always use delta time — never hardcode increments

  if (!noMotion) {
    // Put all time-based motion here
    // mesh.rotation.y += dt * 0.5;
  }

  renderer.render(scene, camera);
}

// Start the loop via setAnimationLoop so it can be paused cleanly
renderer.setAnimationLoop(animate);

// ── Pause When Tab Is Hidden ───────────────────────────────────────────────
// setAnimationLoop(null) cleanly stops the loop; setAnimationLoop(animate) restarts it
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    renderer.setAnimationLoop(null); // stops the loop — saves battery and GPU
  } else {
    renderer.setAnimationLoop(animate); // restarts cleanly — no duplicate loop
  }
});
```

---

## Step 5 — Lighting Rules

| Material | Lights Required |
|---|---|
| `MeshBasicMaterial` | ❌ None — ignores all lights by design |
| `MeshStandardMaterial` | ✅ AmbientLight + DirectionalLight minimum |
| `MeshPhongMaterial` | ✅ AmbientLight + DirectionalLight minimum |
| `MeshLambertMaterial` | ✅ AmbientLight minimum |

**Standard lighting setup:**

```javascript
// Fill light — prevents pitch-black shadows on the unlit side
scene.add(new THREE.AmbientLight(0xffffff, 0.4));

// Key light — defines the primary shading direction
const dirLight = new THREE.DirectionalLight(0xffffff, 1.0);
dirLight.position.set(5, 10, 7.5);
scene.add(dirLight);

// Shadows on the key light (renderer.shadowMap.enabled must already be true — see bootstrap)
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 2048;  // 2048 is the sweet spot — 4096 has marginal gain
dirLight.shadow.mapSize.height = 2048;

// Enable shadows only on hero meshes and the ground — not on every object
heroMesh.castShadow = true;
groundPlane.receiveShadow = true;
```

---

## Step 6 — Raycasting Pattern

This is the correct, complete raycasting pattern. Never deviate from this structure:

```javascript
const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();
const interactables = []; // add all interactive meshes to this array

// ── Step A: Store mouse coords on pointermove (cheap — no raycasting here) ──
canvas.addEventListener('pointermove', e => {
  // NDC: X is -1 (left) to +1 (right), Y is +1 (top) to -1 (bottom)
  // The Y axis MUST be negated — missing this negation makes all hits miss
  mouse.x = (e.clientX / canvas.clientWidth) * 2 - 1;
  mouse.y = -(e.clientY / canvas.clientHeight) * 2 + 1;
});

// ── Step B: Also handle touch for mobile ────────────────────────────────────
canvas.addEventListener('touchmove', e => {
  e.preventDefault();
  const t = e.touches[0];
  mouse.x = (t.clientX / canvas.clientWidth) * 2 - 1;
  mouse.y = -(t.clientY / canvas.clientHeight) * 2 + 1;
}, { passive: false });

// ── Step C: Inside your main animate() — raycast once per frame ────────────
// Do NOT redeclare animate() here. Add these lines inside the animate()
// function from the bootstrap in Step 4.

// animate() body — paste inside the existing function:
// {
  const dt = clock.getDelta();

  // setFromCamera MUST come before intersectObjects every frame.
  // It recomputes the ray from the stored mouse position and current camera.
  raycaster.setFromCamera(mouse, camera);

  // true = recursive — required for Groups and GLTF loaded models.
  // Without it, the parent group is tested but has no geometry and always misses.
  const hits = raycaster.intersectObjects(interactables, true);

  if (hits.length > 0) {
    document.body.style.cursor = 'pointer';
    const hit = hits[0].object; // closest intersected mesh
    // hover effect example: hit.material.emissiveIntensity = 0.4;
  } else {
    document.body.style.cursor = 'auto';
  }

  renderer.render(scene, camera);
// }
```

---

## Step 7 — r128 Geometry Compatibility

| Geometry | r128 CDN | Notes |
|---|---|---|
| `BoxGeometry` | ✅ | |
| `SphereGeometry` | ✅ | |
| `CylinderGeometry` | ✅ | |
| `PlaneGeometry` | ✅ | |
| `TorusGeometry` | ✅ | |
| `TorusKnotGeometry` | ✅ | |
| `IcosahedronGeometry` | ✅ | |
| `BufferGeometry` | ✅ | For custom/particle vertex data |
| `CapsuleGeometry` | ❌ | **Introduced in r142 — crashes on r128** |

### Capsule Workaround for r128

```javascript
// A capsule is a cylinder body + two sphere end caps
// CylinderGeometry(0.5, 0.5, 1) spans from y=-0.5 to y=+0.5
// SphereGeometry centered at ±0.5 caps each end perfectly

const mat = new THREE.MeshStandardMaterial({ color: 0x4f46e5 });

const body   = new THREE.Mesh(new THREE.CylinderGeometry(0.5, 0.5, 1, 16), mat);
const topCap = new THREE.Mesh(new THREE.SphereGeometry(0.5, 16, 8), mat);
const botCap = new THREE.Mesh(new THREE.SphereGeometry(0.5, 16, 8), mat);

topCap.position.y =  0.5; // sits flush with the top of the cylinder
botCap.position.y = -0.5; // sits flush with the bottom

const capsule = new THREE.Group();
capsule.add(body, topCap, botCap);
scene.add(capsule);
```

### Geometry Performance Rules

```javascript
// ✅ CORRECT — create once, share across all N meshes
const sharedGeo = new THREE.BoxGeometry(1, 1, 1);
const sharedMat = new THREE.MeshStandardMaterial({ color: 0x4f46e5 });

for (let i = 0; i < 300; i++) {
  const m = new THREE.Mesh(sharedGeo, sharedMat); // one GPU buffer, one GPU material
  m.position.set(Math.random() * 20 - 10, 0, Math.random() * 20 - 10);
  scene.add(m);
}

// ❌ WRONG — creates 300 separate GPU buffers
for (let i = 0; i < 300; i++) {
  const geo = new THREE.BoxGeometry(1, 1, 1); // new GPU allocation every iteration
  scene.add(new THREE.Mesh(geo, sharedMat));
}

// ✅ CORRECT — dispose all GPU resources on removal
function removeMesh(mesh) {
  scene.remove(mesh);
  mesh.geometry.dispose();
  // Dispose every texture map the material references
  ['map', 'normalMap', 'roughnessMap', 'metalnessMap', 'emissiveMap'].forEach(key => {
    if (mesh.material[key]) mesh.material[key].dispose();
  });
  mesh.material.dispose();
}
```

---

## Step 8 — GSAP Integration

### Load Order (CDN — order is critical)

```html
<!-- 1. Three.js core -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<!-- 2. GSAP core -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<!-- 3. ScrollTrigger plugin (skip if not using scroll animations) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
<!-- 4. Your scene script — always last -->
<script src="scene.js"></script>
```

### Plugin Registration (first lines of scene.js)

```javascript
// Register BEFORE any gsap.to() / gsap.from() that uses a scrollTrigger config
gsap.registerPlugin(ScrollTrigger);
```

### Scroll-Driven Camera Path

```javascript
// Camera moves as the user scrolls — scrub:1 adds 1-second cinematic lag
gsap.to(camera.position, {
  x: 5,
  y: 2,
  z: 0,
  ease: 'none', // linear scrub — easing applied by the scroll itself
  scrollTrigger: {
    trigger: '.canvas-wrapper', // CSS selector or DOM element — not an undefined variable
    start: 'top top',
    end: 'bottom bottom',
    scrub: 1 // scrub:true snaps; scrub:1 adds lag for cinematic feel
  }
});
```

### Timeline for Entrance Sequences

```javascript
// Sequence: mesh rises → rotates → camera pulls back
const tl = gsap.timeline({ defaults: { ease: 'power2.out' } });

tl.from(mesh.position, { y: -3, duration: 1 })
  .to(mesh.rotation, { y: Math.PI, duration: 1 }, '-=0.3') // overlap by 0.3s
  .to(camera.position, { z: 2, duration: 1.5 });
```

### Tweening Material Opacity

```javascript
// IMPORTANT: transparent must be true BEFORE the tween starts
// Setting it inside onStart is too late — the first frame renders opaque
mesh.material.transparent = true;
gsap.to(mesh.material, { opacity: 0, duration: 1 });
```

---

## Step 9 — Particle System Pattern

```javascript
// ── Setup (runs once before the animation loop) ─────────────────────────────
const COUNT = 3000; // safe mobile baseline — profile before going higher

const particleGeo = new THREE.BufferGeometry();
const positions = new Float32Array(COUNT * 3); // x,y,z for each particle

for (let i = 0; i < COUNT * 3; i++) {
  positions[i] = (Math.random() - 0.5) * 20; // spread across 20-unit cube
}

particleGeo.setAttribute(
  'position',
  new THREE.BufferAttribute(positions, 3)
);

const particles = new THREE.Points(
  particleGeo,
  new THREE.PointsMaterial({ size: 0.05, color: 0xffffff })
);
scene.add(particles);

// ── Animation block — paste INSIDE the animate() from the Step 4 bootstrap ──
// Do NOT redeclare function animate() here. These lines go inside the
// existing function body alongside the renderer.render() call.

// Inside animate() body:
// {
  const dt = clock.getDelta();
  const elapsed = clock.getElapsedTime();

  if (!noMotion) {
    // Mutate particle Y positions using the shared Float32Array
    const pos = particleGeo.attributes.position.array;
    for (let i = 0; i < pos.length; i += 3) {
      pos[i + 1] += Math.sin(elapsed + i) * 0.001; // index i+1 is the Y component
    }
    // REQUIRED: without this flag the GPU still uses the old buffer — particles freeze
    particleGeo.attributes.position.needsUpdate = true;

    // Gentle global Y-axis rotation — zero per-particle CPU cost
    particles.rotation.y += dt * 0.05;
  }

  renderer.render(scene, camera);
// }

// Start the loop after all setup is complete
renderer.setAnimationLoop(animate);
```

---

## Step 10 — Pre-Delivery Validation

Run through every item before delivering any Three.js scene.

### Setup
- [ ] CDN URL is exact r128 path — not `@latest` or `unpkg`
- [ ] No `THREE.CapsuleGeometry` anywhere — verify with text search
- [ ] OrbitControls loaded from examples/js path if used
- [ ] Single `WebGLRenderer` — search for `new THREE.WebGLRenderer` — must appear exactly once
- [ ] Pixel ratio capped: `Math.min(window.devicePixelRatio, 2)`

### Loop and Timing
- [ ] `renderer.setAnimationLoop(animate)` drives the loop — no `requestAnimationFrame` inside animate
- [ ] `document.visibilitychange` pauses and resumes via `setAnimationLoop(null)` / `setAnimationLoop(animate)`
- [ ] All motion uses `clock.getDelta()` — no `+= 0.01` or fixed increments
- [ ] `prefers-reduced-motion` checked — motion skipped when true

### Scene Quality
- [ ] `renderer.shadowMap.enabled = true` set before any `castShadow` flags
- [ ] AmbientLight + DirectionalLight present for any PBR or Phong material
- [ ] Camera `lookAt` set — subject fills 50–70% of the viewport
- [ ] `camera.updateProjectionMatrix()` called in resize handler
- [ ] `renderer.toneMapping` and `renderer.outputEncoding` set for realistic color

### Interaction
- [ ] One shared `Raycaster` — `new THREE.Raycaster()` appears exactly once
- [ ] `raycaster.setFromCamera(mouse, camera)` called before `intersectObjects` in animate
- [ ] NDC `mouse.y` is **negated**: `mouse.y = -(e.clientY / h) * 2 + 1`
- [ ] `cursor: pointer` on hit; `cursor: auto` on miss
- [ ] Touch events handled alongside mouse events

### Performance and Memory
- [ ] Geometry created once and shared — no `new XxxGeometry()` inside loops or animate
- [ ] `dispose()` path exists for geometry + material + all texture maps on removal
- [ ] `particleGeo.attributes.position.needsUpdate = true` set after per-frame buffer mutation
- [ ] Particle count ≤ 5000 without explicit mobile profiling
- [ ] `InstancedMesh` used for groups of 50+ identical objects

### Accessibility
- [ ] `role="img"` and `aria-label` set on `renderer.domElement`
- [ ] `prefers-reduced-motion` respected — auto-rotation and particles stop or slow
- [ ] Canvas has a sensible CSS `display` and is reachable by keyboard focus order

---

## Common r128 CDN Pitfalls — Quick Reference

| Symptom | Root Cause | Fix |
|---|---|---|
| Black scene | No lights + `MeshStandardMaterial` | Add `AmbientLight` + `DirectionalLight` |
| `CapsuleGeometry is not a constructor` | r142 geometry on r128 | Replace with `CylinderGeometry` + two `SphereGeometry` caps |
| `OrbitControls is not a constructor` | Core CDN only loaded | Load `examples/js/controls/OrbitControls.min.js` separately |
| Shadows invisible | `castShadow` set but `renderer.shadowMap.enabled` never true | Set `renderer.shadowMap.enabled = true` first |
| Scene stretches on resize | Stale `camera.aspect` | Call `camera.updateProjectionMatrix()` in resize handler |
| Particles frozen mid-animation | Missing `needsUpdate = true` | Set `particleGeo.attributes.position.needsUpdate = true` after mutation |
| Raycasting always misses | Y not negated in NDC | `mouse.y = -(e.clientY / h) * 2 + 1` |
| Raycasting misses GLTF model | Missing `recursive` flag | `intersectObjects(targets, true)` |
| Memory leak on scene switch | No `dispose()` calls | `geo.dispose()`, `mat.dispose()`, `tex.dispose()` for every map |
| VRAM exhaustion after minutes | New geometry inside loop | Create geometry once, share the reference |
| Tab resume starts duplicate loop | Mixed RAF + `setAnimationLoop` | Use `renderer.setAnimationLoop()` only — no RAF inside animate |
| `opacity` tween has no effect | `transparent` not set before tween | Set `mesh.material.transparent = true` before `gsap.to(material, { opacity })` |
| `ScrollTrigger` throws at runtime | Plugin not registered | Call `gsap.registerPlugin(ScrollTrigger)` before any `scrollTrigger` config |
