# Virtual Try-On (VTO) - Technical Documentation

## Project Overview

This is a **real-time WebGL-based virtual glasses try-on application** that uses face tracking to overlay a 3D glasses model on the user's face via webcam. It features realistic PBR rendering, head pose tracking, temple hinge animation, contact shadows, and occluders.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Technology Stack](#technology-stack)
3. [Core Systems](#core-systems)
4. [Code Analysis - Good Patterns](#code-analysis---good-patterns)
5. [Code Analysis - Hardcoded Values](#code-analysis---hardcoded-values)
6. [Improvements for Production](#improvements-for-production)
7. [Research Opportunities](#research-opportunities)
8. [Technical Deep Dive](#technical-deep-dive)
9. [Performance Considerations](#performance-considerations)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        VTO APPLICATION FLOW                            │
└─────────────────────────────────────────────────────────────────────────┘

  ┌──────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────┐
  │  Webcam  │────▶│ MediaPipe    │────▶│  Head Pose  │────▶│  Three.js│
  │  Video   │     │ FaceMesh     │     │  Calculator │     │  Render  │
  └──────────┘     └──────────────┘     └─────────────┘     └──────────┘
                        │                    │                   │
                   468 facial          Position,          3D Glasses
                   landmarks           Scale,              Model with
                                       Rotation            PBR Materials

  ┌──────────────────────────────────────────────────────────────────┐
  │                        RENDER LOOP                                │
  │  1. Detect face → 2. Calculate transforms → 3. Update materials  │
  │  4. Update occluders → 5. Update shadows → 6. Render frame      │
  └──────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| 3D Rendering | Three.js | 0.160.0 | WebGL rendering engine |
| Face Detection | MediaPipe FaceMesh | 0.4 | 468 facial landmarks |
| ML Runtime | TensorFlow.js | 4.10.0 | ML model inference |
| 3D Format | GLB (glTF) | - | 3D model format |
| Video | WebRTC | - | Camera access |

### External Dependencies (CDN)
```
https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.10.0
https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh@0.4/face_mesh.js
https://cdn.jsdelivr.net/npm/@tensorflow-models/face-landmarks-detection@1.0.6
https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js
https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/
```

---

## Core Systems

### 1. Face Tracking System

**Location:** Lines 911-975 (`getHeadRotation` function)

The system uses 6 key facial landmarks to calculate head pose:

```javascript
// Key landmarks used
const le = keypoints[33];    // Left eye
const re = keypoints[263];   // Right eye
const nose = keypoints[1];   // Nose tip
const chin = keypoints[152]; // Chin
const forehead = keypoints[10]; // Forehead
```

**Rotation Calculations:**

| Rotation | Method | Formula |
|----------|--------|---------|
| **Roll** | Eye angle | `-Math.atan2(re.y - le.y, re.x - le.x)` |
| **Yaw** | Eye depth difference | `(re.z - le.z) / eyeDistX` |
| **Pitch** | Nose position relative to eye line | `(noseFrac - PITCH_BIAS)` |

**Deadzone Filtering:**
```javascript
// Prevents jitter from small movements
ROLL_DEADZONE_DEG = 1.0    // degrees
YAW_DEADZONE = 0.015       // radians
PITCH_DEADZONE = 0.02      // radians
```

**Strength Multipliers:**
```javascript
YAW_STRENGTH = 0.75       // How much yaw affects rotation
PITCH_STRENGTH = 3.0       // How much pitch affects rotation
ROLL_STRENGTH = 1.15       // How much roll affects rotation
```

---

### 2. 3D Glasses Positioning

**Location:** Lines 1380-1400

The glasses are positioned using a multi-step process:

```javascript
// Step 1: Calculate scale based on face width
const desiredFrameWidth = faceWidthWorld * FRAME_WIDTH_TO_FACE_WIDTH;
const rawScale = desiredFrameWidth / modelAnchors.modelFrameWidth * MODEL_SIZE_FIX;

// Step 2: Apply rotation from head pose
glasses.rotation.set(
  BASE_ROTATION_X + smoothRotationX,
  BASE_ROTATION_Y + smoothRotationY,
  BASE_ROTATION_Z + smoothRotationZ
);

// Step 3: Calculate anchor offset (where nose touches glasses)
const anchorOffset = modelAnchors.noseAnchorLocal.clone()
  .multiplyScalar(lastScale)
  .applyEuler(glasses.rotation);

// Step 4: Position at nose bridge minus anchor offset
const targetPosition = noseWorld.clone().sub(anchorOffset);
targetPosition.x += MODEL_OFFSET_X;
targetPosition.y += MODEL_OFFSET_Y;
targetPosition.z += MODEL_OFFSET_Z;
```

**Key Anchors:**
- `noseAnchorLocal`: Local position of nosepads on the 3D model
- Used to offset the model so nosepads align with user's nose bridge

---

### 3. PBR Materials System

**Location:** Lines 542-598 (material creation functions)

The application applies different PBR materials based on mesh classification:

#### 3.1 Lens Material (`makeLensMaterial`)
```javascript
{
  color: currentLensColor,
  transparent: true,
  opacity: currentLensOpacity,
  roughness: 0.025,           // Very smooth glass
  metalness: 0,               // Non-metallic
  transmission: 0.45,         // Light passes through
  thickness: 0.035,            // Glass thickness for refraction
  ior: 1.52,                  // Index of Refraction (glass)
  clearcoat: 1.0,              // Anti-reflective coating
  clearcoatRoughness: 0.02,
  clearcoatIOR: 1.5,
  side: THREE.DoubleSide
}
```

**Good for:** Realistic glass/plastic lenses with light transmission

#### 3.2 Frame Material (`makeFrameMaterial`)
```javascript
{
  roughness: 0.25,            // Semi-glossy
  metalness: 0.25,            // Slightly metallic
  reflectivity: 0.5,
  clearcoat: 1.0,             // High gloss layer
  clearcoatRoughness: 0.08,   // Very smooth clearcoat
  clearcoatIOR: 1.5,
  iridescence: 1.0,           // Thin-film interference
  iridescenceIOR: 1.3,
  iridescenceThicknessRange: [100, 400], // nanometers
  sheen: 0.25,                // Micro-fiber sheen
  sheenRoughness: 0.3,
  sheenColor: 0xffffff,
  envMapIntensity: 1.5,      // Strong reflections
  side: THREE.DoubleSide
}
```

**Good for:** Premium acetate/metal frame appearance with iridescent coating

#### 3.3 Metal Material (`makeMetalMaterial`)
```javascript
{
  roughness: 0.18,            // Polished
  metalness: 0.95,            // Highly metallic
  reflectivity: 0.9,          // High reflectivity
  clearcoat: 0.8,
  clearcoatRoughness: 0.1,
  clearcoatIOR: 1.5,
  envMapIntensity: 2.0,      // Very strong reflections
  side: THREE.DoubleSide
}
```

**Good for:** Hinges, screws, metal temple arms

---

### 4. Mesh Classification

**Location:** Lines 472-498

The system classifies meshes to apply appropriate materials:

```javascript
function isLensMesh(mesh, mat) {
  const name = getMaterialName(mesh, mat);
  return (
    name.includes("lens") ||
    name.includes("glass") ||
    mesh.name === "LensesInterior" ||
    mesh.name === "LensesExterior" ||
    (mat?.transparent && mat.opacity < 0.75)
  );
}

function isMetalMesh(mesh, mat) {
  const name = getMaterialName(mesh, mat);
  return (
    name.includes("metal") ||
    name.includes("hinge") ||
    name.includes("screw") ||
    name.includes("gold") ||
    name.includes("silver") ||
    (mat?.metalness > 0.45)
  );
}
```

---

### 5. Temple Hinge Rig

**Location:** Lines 775-885

The temple hinge system creates pivot points at the hinges:

```javascript
// Step 1: Find hinge world position
function getTempleHingeWorld(templeObject) {
  const box = getObjectBoxWorld(templeObject);
  const center = box.getCenter(new THREE.Vector3());
  const hingeZ = box.max.z; // Use max Z as hinge
  return new THREE.Vector3(center.x, center.y, hingeZ);
}

// Step 2: Create pivot groups
const leftGroup = new THREE.Group();
leftGroup.position.copy(worldToRootLocal(root, getTempleHingeWorld(specsParts.templeLeft)));
root.add(leftGroup);

// Step 3: Attach temple parts to pivot
leftGroup.attach(specsParts.templeLeft);
leftGroup.attach(specsParts.earhookLeft);

// Step 4: Animate based on ear positions
function updateTempleHingesToFace(leftFaceWorld, rightFaceWorld) {
  const leftTarget = glasses.worldToLocal(leftFaceWorld.clone()).sub(templeRig.leftGroup.position);
  const angle = signedAngleXZ(templeRig.leftBaseVector, leftTarget);
  templeRig.leftGroup.rotation.y = smoothAngle;
}
```

---

### 6. Occluder System

**Location:** Lines 1209-1304

Two occluders hide parts of the face behind the glasses:

#### 6.1 Face Mesh Occluder
```javascript
// Creates cone from face oval points
const positions = [];
for (const index of FACE_OVAL_POINTS) {  // 34 points
  const p = keypoints[index];
  const w = screenToThree(p.x, p.y);
  // Offset backward from face
  w.x += faceZAxis.x * FACE_OCCL_FWD_OFFSET;
  w.y += faceZAxis.y * FACE_OCCL_FWD_OFFSET;
  w.z += faceZAxis.z * FACE_OCCL_FWD_OFFSET;
  positions.push(w.x, w.y, w.z);
}

// Add center point for cone apex
const center = calculateFaceCenter(keypoints);
center.x -= faceZAxis.x * coneDepth;
positions.push(center.x, center.y, center.z);

// Create triangle fan
const indices = [];
for (let i = 0; i < FACE_OVAL_POINTS.length; i++) {
  indices.push(centerIndex, i, (i + 1) % FACE_OVAL_POINTS.length);
}
```

**Purpose:** Hides nose bridge area behind glasses

#### 6.2 Nose Occluder
```javascript
// Creates fan from nose outline
const NOSE_OUTLINE = [6, 197, 195, 5, 168, 358, 429, 437, 420, 360, 331, 279, 278, 344, 1, 326, 97, 2, 48, 49, 102, 131, 209, 217, 198, 129];
// 21 points around nose perimeter + nose tip
```

**Purpose:** Additional occlusion for nose area

---

### 7. Contact Shadows

**Location:** Lines 563-670

Sprite-based shadows for grounding the glasses:

```javascript
// Shadow types
- bridgeShadow:    Small shadow under nose bridge
- frameShadow:     Main frame shadow on face
- leftTempleShadow: Left temple arm shadow
- rightTempleShadow: Right temple arm shadow

// Dynamic opacity based on head rotation
leftTempleShadow.material.opacity = yaw > 0 ? 0.45 : 0.85;
// More visible when looking away (temples are more visible)
```

---

### 8. Color Variant System

**Location:** Lines 680-756, 135-161

User can select from 7 color variants:

| # | Name | Frame Hex | Lens Hex | Lens Opacity | Transmission |
|---|------|-----------|----------|--------------|--------------|
| 1 | Default | #111111 | #dfefff | 0.24 | 0.45 |
| 2 | Black | #1a1a1a | #1a1a1a | 0.85 | 0.05 |
| 3 | Gold | #c9a86c | #2d1f0f | 0.35 | 0.35 |
| 4 | Mint | #3d3d3d | #00ffaa | 0.30 | 0.50 |
| 5 | Tortoise | #8b4513 | #f5deb3 | 0.20 | 0.60 |
| 6 | Clear | #2a2a2a | #ffffff | 0.03 | 0.95 |
| 7 | Dark Sunglasses | #333333 | #1a1a2e | 0.55 | 0.25 |

---

### 9. Lighting Setup

**Location:** Lines 427-475

Professional 4-point studio lighting:

```javascript
// 1. Hemisphere Light (ambient)
{
  skyColor: 0xffffff,
  groundColor: 0x444444,
  intensity: 1.25
}

// 2. Key Light (main light, casts shadows)
{
  color: 0xffffff,
  intensity: 2.0,
  position: (-2, 2.5, 4),
  castShadow: true,
  shadowMapSize: 2048
}

// 3. Fill Light (softer, cooler)
{
  color: 0xc8d8ff,
  intensity: 0.65,
  position: (3, 0.5, 3)
}

// 4. Rim Light (backlight for edges)
{
  color: 0xffffff,
  intensity: 1.0,
  position: (0, 2, -4)
}

// 5. Accent Point Lights (for reflections)
accent1: 0xffeedd at (-3, 1, 2), intensity 0.4
accent2: 0xddeeff at (3, 2, 1), intensity 0.3
```

**Environment Map:**
```javascript
const pmrem = new THREE.PMREMGenerator(renderer);
const room = new RoomEnvironment();
scene.environment = pmrem.fromScene(room, 0.02).texture;
```

---

## Code Analysis - Good Patterns

### ✅ 1. Smooth Animation Interpolation
```javascript
// Position smoothing - prevents jitter
lastPosition.lerp(targetPosition, POSITION_SMOOTHING);  // 0.95

// Scale smoothing
lastScale = THREE.MathUtils.lerp(lastScale, rawScale, SCALE_SMOOTHING);  // 0.25

// Head rotation smoothing
smoothRotationX = THREE.MathUtils.lerp(smoothRotationX, r.x, HEAD_ROTATION_SMOOTHING);  // 0.25

// Temple hinge smoothing
smoothLeftTempleRotY = THREE.MathUtils.lerp(smoothLeftTempleRotY, la, TEMPLE_ROTATION_SMOOTHING);  // 0.18
```

**Why good:** Creates smooth, natural-looking animation that doesn't jitter with noisy facial landmark detection

---

### ✅ 2. Separation of Concerns
- Material creation functions are separate (`makeLensMaterial`, `makeFrameMaterial`, `makeMetalMaterial`)
- Occluder creation is separate from main render loop
- Temple hinge rig creation is separate from animation

---

### ✅ 3. Robust Mesh Classification
```javascript
// Multiple ways to identify lens meshes
function isLensMesh(mesh, mat) {
  const name = getMaterialName(mesh, mat);
  return (
    name.includes("lens") ||
    name.includes("glass") ||
    mesh.name === "LensesInterior" ||
    mesh.name === "LensesExterior" ||
    (mat?.transparent && mat.opacity < 0.75)
  );
}
```

**Why good:** Handles different GLB naming conventions

---

### ✅ 4. Map Copying for Textures
```javascript
function copyCommonMaps(src, dst) {
  dst.map = src.map || null;
  dst.normalMap = src.normalMap || null;
  dst.roughnessMap = src.roughnessMap || null;
  dst.metalnessMap = src.metalnessMap || null;
  dst.alphaMap = src.alphaMap || null;
  dst.aoMap = src.aoMap || null;
}
```

**Why good:** Preserves original textures while changing material properties

---

### ✅ 5. Deadzone Filtering
```javascript
function applyDeadzone(v, d) {
  return Math.abs(v) < d ? 0 : v;
}

// Applied to rotations
yaw = THREE.MathUtils.clamp(
  applyDeadzone(yaw, YAW_DEADZONE),  // 0.015
  -maxYaw, maxYaw
);
```

**Why good:** Prevents micro-jitter from small head movements

---

### ✅ 6. Color Space Handling
```javascript
// Proper color space for textures
if (src.map) {
  src.map.colorSpace = THREE.SRGBColorSpace;
}

// Renderer output
renderer.outputColorSpace = THREE.SRGBColorSpace;
```

**Why good:** Ensures consistent colors across different displays

---

### ✅ 7. Flexible GLB Part Detection
```javascript
// Tries multiple possible names
specsParts.frames = model.getObjectByName("Frames") || model.getObjectByName("Frames_1");
specsParts.templeLeft = model.getObjectByName("TempleLeft") || model.getObjectByName("TempleLeft_1");
```

**Why good:** Handles different export naming conventions

---

## Code Analysis - Hardcoded Values

### ⚠️ 1. Face Landmark Indices

```javascript
// These are hardcoded MediaPipe landmark indices
const le = keypoints[33];    // Left eye - always 33
const re = keypoints[263];   // Right eye - always 263
const nose = keypoints[1];   // Nose tip - always 1
const chin = keypoints[152]; // Chin - always 152
const forehead = keypoints[10]; // Forehead - always 10
```

**Issue:** Not documented, magic numbers
**Improvement:** Create named constants

---

### ⚠️ 2. FACE_OVAL_POINTS Array

```javascript
const FACE_OVAL_POINTS = [
  10, 338, 297, 332, 284, 251, 389, 356,
  454, 323, 361, 288, 397, 365, 379, 378,
  400, 377, 152, 148, 176, 149, 150, 136,
  172, 58, 132, 93, 234, 127, 162, 21,
  54, 103, 67, 109
];
```

**Issue:** Hardcoded, no explanation of what each point represents
**Improvement:** Add comments explaining these are the face contour

---

### ⚠️ 3. NOSE_OUTLINE Array

```javascript
const NOSE_OUTLINE = [
  6, 197, 195, 5, 168,
  358, 429, 437, 420, 360,
  331, 279, 278, 344,
  1, 326, 97, 2,
  48, 49, 102,
  131, 209, 217, 198, 129
];
```

**Issue:** Same as above
**Improvement:** Document source and purpose

---

### ⚠️ 4. Model File Name

```javascript
const GLB_FILE = "SunglassesKhronos.glb";
```

**Issue:** Single hardcoded file
**Improvement:** Allow loading different GLB files

---

### ⚠️ 5. All Configuration in Single File

```javascript
// About 30+ configuration constants spread throughout
MODEL_SIZE_FIX = 1.15
FRAME_WIDTH_TO_FACE_WIDTH = 0.92
MODEL_OFFSET_Y = -0.20
MODEL_OFFSET_Z = 0.15
POSITION_SMOOTHING = 0.95
// ... and many more
```

**Issue:** Hard to tune, no separation between user-tunable vs internal
**Improvement:** Create configuration object or JSON file

---

### ⚠️ 6. Render Resolution

```javascript
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2.5));
```

**Issue:** Capped at 2.5, doesn't adapt to device performance
**Improvement:** Adaptive quality based on FPS monitoring

---

### ⚠️ 7. Video Resolution

```javascript
video: {
  width: { ideal: 640 },
  height: { ideal: 480 }
}
```

**Issue:** Fixed resolution, doesn't adapt to camera capabilities
**Improvement:** Query available resolutions and select optimal

---

### ⚠️ 8. No Error Recovery for GLB Parts

```javascript
// If parts aren't found, they simply remain null
specsParts.frames = model.getObjectByName("Frames") || model.getObjectByName("Frames_1");
// No fallback or error message to user
```

**Issue:** Silent failures
**Improvement:** Add validation and user feedback

---

## Improvements for Production

### 🚀 1. Configuration Management

**Current:** All constants scattered in code
**Improvement:** Create structured config system

```javascript
// Proposed config structure
const CONFIG = {
  model: {
    file: "SunglassesKhronos.glb",
    sizeFix: 1.15,
    frameWidthRatio: 0.92,
    offsets: { x: 0, y: -0.20, z: 0.15 }
  },
  tracking: {
    smoothing: {
      position: 0.95,
      scale: 0.25,
      rotation: 0.25
    },
    deadzones: {
      yaw: 0.015,
      pitch: 0.02,
      roll: 1.0
    },
    strengths: {
      yaw: 0.75,
      pitch: 3.0,
      roll: 1.15
    }
  },
  rendering: {
    pixelRatio: { min: 1, max: 2.5 },
    shadowMapSize: 2048
  },
  colors: [...],
  lighting: {...}
};
```

---

### 🚀 2. Multi-Model Support

**Current:** Single GLB file
**Improvement:** Support multiple glasses models

```javascript
const GLASSES_MODELS = [
  { id: "sunglasses", name: "Sunglasses", file: "SunglassesKhronos.glb" },
  { id: "eyeglasses", name: "Eyeglasses", file: "EyeglassesKhronos.glb" },
  { id: "aviator", name: "Aviator", file: "Aviator.glb" }
];
```

---

### 🚀 3. Adaptive Quality System

**Current:** Fixed quality
**Improvement:** FPS-based quality adjustment

```javascript
class AdaptiveQuality {
  constructor() {
    this.targetFPS = 30;
    this.checkInterval = 1000;
    this.qualityLevels = [1.0, 1.5, 2.0, 2.5];
  }

  monitor() {
    const fps = calculateFPS();
    if (fps < this.targetFPS * 0.8) {
      this.decreaseQuality();
    } else if (fps > this.targetFPS * 1.2) {
      this.increaseQuality();
    }
  }
}
```

---

### 🚀 4. Model Part Validation

**Current:** Silent failures
**Improvement:** Detailed validation

```javascript
function validateModelParts(model) {
  const required = ["Frames", "Lenses", "TempleLeft", "TempleRight"];
  const missing = [];

  for (const part of required) {
    if (!model.getObjectByName(part)) {
      missing.push(part);
    }
  }

  if (missing.length > 0) {
    console.warn(`Missing model parts: ${missing.join(", ")}`);
    return false;
  }
  return true;
}
```

---

### 🚀 5. Camera Resolution Selection

**Current:** Fixed 640x480
**Improvement:** Dynamic selection

```javascript
async function getOptimalCameraSettings() {
  const constraints = await navigator.mediaDevices.getSupportedConstraints();
  const devices = await navigator.mediaDevices.enumerateDevices();

  // Find back camera with highest resolution
  const cameras = devices.filter(d => d.kind === "videoinput");
  // Test resolutions and select optimal
}
```

---

### 🚀 6. Progressive Loading

**Current:** Single loading screen
**Improvement:** Staged loading with progress

```javascript
async function progressiveLoad() {
  // Stage 1: Camera (immediate)
  // Stage 2: Three.js init (200ms)
  // Stage 3: GLB load (1-2s)
  // Stage 4: FaceMesh load (2-3s)
  // Stage 5: First detection (variable)
}
```

---

### 🚀 7. Offline Support (PWA)

**Current:** Requires internet
**Improvement:** Service worker caching

```javascript
// sw.js
const CACHE_NAME = "vto-v1";
const ASSETS = [
  "/vto.html",
  "/SunglassesKhronos.glb",
  "https://cdn.jsdelivr.net/npm/three@0.160.0/..."
];
```

---

### 🚀 8. Accessibility

**Current:** No accessibility features
**Improvement:** Keyboard navigation, ARIA

```javascript
// Keyboard shortcuts for color selection
document.addEventListener("keydown", (e) => {
  if (e.key >= "1" && e.key <= "7") {
    selectColorOption(parseInt(e.key) - 1);
  }
});

// ARIA labels
<div class="color-option" role="radio" aria-label="Black lenses" tabindex="0">
```

---

### 🚀 9. Mobile Optimization

**Current:** Desktop-focused
**Improvement:** Touch controls, orientation

```javascript
// Touch to switch colors
document.querySelectorAll(".color-option").forEach((opt, i) => {
  opt.addEventListener("touchstart", () => selectColorOption(i));
});

// Handle orientation change
window.addEventListener("orientationchange", () => {
  resizeCanvas();
  updateCamera();
});
```

---

### 🚀 10. Analytics & Telemetry

**Current:** None
**Improvement:** Usage tracking

```javascript
const analytics = {
  trackEvent(category, action, label) {
    // Track color selections
    // Track detection failures
    // Track performance issues
  }
};
```

---

## Research Opportunities

### 🔬 1. Advanced Face Tracking

**Current:** MediaPipe FaceMesh (468 landmarks)
**Potential Improvements:**

| Technology | Pros | Cons | Research Direction |
|------------|------|------|-------------------|
| MediaPipe Iris | Better eye tracking | More compute | Implement iris tracking for better frame fit |
| ARKit Blendshapes | iOS native | Apple only | Research cross-platform alternative |
| OpenCV + DLib | Lightweight | Less accurate | Optimize for low-end devices |
| Custom ML Model | Customizable | Training needed | Research transfer learning |

**Research Tasks:**
- [ ] Compare accuracy of different face tracking solutions
- [ ] Test performance on various devices
- [ ] Research iris tracking for pupillary distance (PD)

---

### 🔬 2. Occluder Optimization

**Current:** Geometry rebuilt every frame (CPU-intensive)

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| Stencil Buffer | Use WebGL stencil for occlusion | Research stencil buffer implementation |
| Depth-based | Use depth texture | Research depth-only rendering |
| Shader-based | Fragment shader occlusion | Research custom shaders |

**Research Tasks:**
- [ ] Benchmark current occluder performance
- [ ] Implement stencil buffer approach
- [ ] Compare frame rates

---

### 🔬 3. Advanced Material Effects

**Current:** Basic PBR with iridescence

**Potential Improvements:**

| Effect | Description | Research Direction |
|--------|-------------|-------------------|
| Fresnel | Edge reflectivity | Research Fresnel equations |
| Dispersion | Rainbow refraction | Research chromatic aberration |
| Coat Scratches | Realistic wear | Research procedural scratches |
| Anti-reflective | Multi-layer coating | Research AR coating simulation |

**Research Tasks:**
- [ ] Implement Fresnel effect for more realistic reflections
- [ ] Add procedural scratch/wear maps
- [ ] Research real anti-reflective coating physics

---

### 🔬 4. Physics-Based Temple Animation

**Current:** Simple angle-based rotation

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| Spring Physics | Elastic temple movement | Research spring dynamics |
| Inverse Kinematics | IK for ear positions | Research IK implementation |
| Soft Body | Flexible temple | Research soft body physics |

**Research Tasks:**
- [ ] Add spring physics for natural bounce
- [ ] Research real temple arm flexibility

---

### 🔬 5. Lighting Improvements

**Current:** 4-point + environment

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| HDRI Environment | High-quality reflections | Research HDRI acquisition |
| Image-Based Lighting | Photo-realistic | Research IBL techniques |
| Real-time Shadows | Dynamic shadow quality | Research PCF and PCSS |
| Screen Space Ambient Occlusion | Contact shadows | Research SSAO implementation |

**Research Tasks:**
- [ ] Find free HDRI environment maps
- [ ] Implement screen-space ambient occlusion
- [ ] Research shadow optimization for mobile

---

### 🔬 6. Performance Optimization

**Current:** ~30 FPS on modern devices

**Potential Improvements:**

| Technique | Description | Research Direction |
|----------|-------------|-------------------|
| WebGPU | Next-gen graphics | Research WebGPU API |
| WebGL 2.0 | Better features | Research WebGL 2 features |
| Instanced Rendering | Batch similar meshes | Research instancing |
| Worker Threads | Offload processing | Research Web Workers |

**Research Tasks:**
- [ ] Benchmark WebGL 2 vs WebGL 1
- [ ] Research WebGPU availability
- [ ] Implement mesh instancing for multiple occluders

---

### 🔬 7. Multi-Face Support

**Current:** Single face detection

**Research Areas:**
- [ ] Detect multiple faces simultaneously
- [ ] Support different face sizes
- [ ] Handle face occlusions between people

---

### 🔬 8. AR Integration

**Current:** WebGL overlay on video

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| WebXR | Native AR support | Research WebXR Device API |
| Scene Understanding | Surface detection | Research AR session |
| Light Estimation | Match lighting | Research ambient light API |

**Research Tasks:**
- [ ] Check WebXR browser support
- [ ] Implement WebXR fallback
- [ ] Research light estimation API

---

### 🔬 9. Real-time Color Customization

**Current:** 7 preset colors

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| Color Picker | Full color selection | Research color picker UI |
| Gradient Lenses | Gradient lens colors | Research gradient textures |
| Photo Match | Match to photo | Research color extraction |

---

### 🔬 10. AI-Powered Fit Prediction

**Current:** Manual tuning

**Potential Improvements:**

| Approach | Description | Research Direction |
|----------|-------------|-------------------|
| Face Shape Analysis | Recommend styles | Research ML classification |
| PD Measurement | Auto pupillary distance | Research distance estimation |
| Virtual Try-Before | Preview different styles | Research style recommendations |

**Research Tasks:**
- [ ] Research face shape classification
- [ ] Implement automatic PD measurement
- [ ] Create style recommendation engine

---

## Technical Deep Dive

### Face Landmark Coordinate System

MediaPipe FaceMesh uses normalized coordinates:
- X: -1 to +1 (left to right)
- Y: -1 to +1 (top to bottom)
- Z: distance from camera (negative = farther)

```javascript
// Conversion from MediaPipe to Three.js
function screenToThree(x, y) {
  const nx = (x / WIDTH) * 2 - 1;  // Convert to -1...+1
  const ny = -(y / HEIGHT) * 2 + 1; // Flip Y, convert to -1...+1

  // Project to camera space
  const distance = camera.position.z;
  const visibleHeight = 2 * Math.tan(fov/2) * distance;
  const visibleWidth = visibleHeight * aspect;

  return new THREE.Vector3(
    nx * visibleWidth / 2,
    ny * visibleHeight / 2,
    0
  );
}
```

### Head Rotation Math

**Roll (rotation around Z-axis):**
```javascript
// Angle between left and right eye
roll = -Math.atan2(re.y - le.y, re.x - le.x);
```

**Yaw (rotation around Y-axis):**
```javascript
// How much one eye is in front of the other
yaw = (re.z - le.z) / eyeDistX;
```

**Pitch (rotation around X-axis):**
```javascript
// Nose position relative to eye line
const eyeMidY = (le.y + re.y) / 2;
const noseFrac = (nose.y - eyeMidY) / faceHeight;
pitch = (noseFrac - PITCH_BIAS);
```

### PBR Material Properties Explained

| Property | Range | Effect |
|----------|-------|--------|
| `roughness` | 0-1 | 0 = mirror, 1 = matte |
| `metalness` | 0-1 | 0 = dielectric, 1 = metal |
| `clearcoat` | 0-1 | Extra glossy layer |
| `iridescence` | 0-1 | Rainbow thin-film effect |
| `transmission` | 0-1 | Light passes through (glass) |
| `ior` | 1-2.5 | Index of refraction |

### Three.js Render Loop Best Practices

```javascript
function detect() {
  // 1. Check if ready
  if (!detector || !glasses || !modelAnchors) {
    renderer.render(scene, camera);
    requestAnimationFrame(detect);  // Continue loop
    return;
  }

  // 2. Process frame
  const faces = await detector.estimateFaces(video, {
    flipHorizontal: true  // Mirror for selfie camera
  });

  // 3. Update 3D scene
  if (faces.length > 0) {
    updateGlasses(faces[0].keypoints);
  }

  // 4. Render
  renderer.render(scene, camera);

  // 5. Request next frame
  requestAnimationFrame(detect);
}
```

---

## Performance Considerations

### Current Performance Profile

| Operation | Estimated Cost |
|-----------|---------------|
| Face detection (MediaPipe) | ~15-25ms |
| Geometry updates (occluders) | ~2-5ms |
| Material updates | ~0.5ms |
| Rendering | ~10-15ms |
| **Total per frame** | ~30-50ms (~20-30 FPS) |

### Optimization Targets

| Target Device | Target FPS | Max Frame Time |
|--------------|------------|----------------|
| High-end desktop | 60 | 16ms |
| Mid-range desktop | 30 | 33ms |
| Mobile | 30 | 33ms |

### Profiling Tools

```javascript
// Add performance tracking
const frameTimes = [];
function profileFrame() {
  const start = performance.now();
  // ... frame work ...
  const duration = performance.now() - start;
  frameTimes.push(duration);
  if (frameTimes.length > 60) frameTimes.shift();

  const avg = frameTimes.reduce((a,b) => a+b) / frameTimes.length;
  console.log(`FPS: ${Math.round(1000/avg)}, Frame: ${avg.toFixed(2)}ms`);
}
```

### Memory Management

```javascript
// Dispose geometries to prevent memory leaks
function disposeOccluders() {
  if (faceMeshGeometry) {
    faceMeshGeometry.dispose();
    faceMeshGeometry = null;
  }
  if (noseOccluderGeometry) {
    noseOccluderGeometry.dispose();
    noseOccluderGeometry = null;
  }
}

// Called when unloading
window.addEventListener("beforeunload", () => {
  disposeOccluders();
  renderer.dispose();
});
```

---

## File Structure

```
/live
├── vto.html                    # Main application (single file)
├── SunglassesKhronos.glb       # 3D glasses model
├── PROJECT_DOCUMENTATION.md    # This file
```

---

## Appendix: Complete Configuration Reference

### REALISM Configuration (Lines 251-283)
```javascript
const REALISM = {
  // Frame material
  frameRoughness: 0.25,           // [0-1] Surface smoothness
  frameMetalness: 0.25,           // [0-1] Metallic appearance
  frameClearcoat: 1.0,            // [0-1] Extra clear layer
  frameClearcoatRoughness: 0.08,  // [0-1] Clearcoat smoothness
  frameIridescence: 1.0,          // [0-1] Rainbow effect
  frameIridescenceIOR: 1.3,       // [1+] Iridescence refraction
  frameIridescenceThicknessRange: [100, 400], // nanometers
  frameSheen: 0.25,               // [0-1] Micro-fiber sheen
  frameSheenRoughness: 0.3,      // [0-1] Sheen smoothness
  frameSheenColor: 0xffffff,
  frameReflectivity: 0.5,        // [0-1] Reflection intensity

  // Metal material
  metalRoughness: 0.18,
  metalMetalness: 0.95,
  metalReflectivity: 0.9,

  // Lens material
  lensOpacity: 0.24,
  lensRoughness: 0.025,
  lensTransmission: 0.45,
  lensThickness: 0.035,

  // Rendering
  toneMappingExposure: 1.15,
  hemiLightIntensity: 1.25,
  keyLightIntensity: 2.0,
  fillLightIntensity: 0.65,
  rimLightIntensity: 1.0,

  // Effects
  contactShadowOpacity: 0.22
};
```

### Tracking Configuration (Lines 219-235)
```javascript
const MODEL_SIZE_FIX = 1.15;           // Global scale multiplier
const FRAME_WIDTH_TO_FACE_WIDTH = 0.92; // Face width ratio
const MODEL_OFFSET_X = 0.0;
const MODEL_OFFSET_Y = -0.20;           // Vertical position offset
const MODEL_OFFSET_Z = 0.15;            // Depth position offset

const POSITION_SMOOTHING = 0.95;
const SCALE_SMOOTHING = 0.25;

// Head rotation
const ENABLE_HEAD_ROTATION = true;
const YAW_STRENGTH = 0.75;
const PITCH_STRENGTH = 3.0;
const ROLL_STRENGTH = 1.15;
const MAX_YAW_DEG = 90;
const MAX_PITCH_DEG = 90;
const MAX_ROLL_DEG = 90;

// Temple hinge
const ENABLE_TEMPLE_HINGE_ROTATION = true;
const MAX_TEMPLE_ROTATION_DEG = 20;

// Occluders
const FACE_OCCL_FWD_OFFSET = -0.75;
const FACE_OCCL_CONE_DEPTH_RATIO = 0.4;
const NOSE_OCCL_FWD_OFFSET = 0.1;
const NOSE_OCCL_CONE_DEPTH = 0.4;
```

---

## Conclusion

This documentation provides a complete technical overview of the Virtual Try-On application. The code is well-structured with good patterns like smooth interpolation, separation of concerns, and robust mesh classification.

**Key Areas for Research:**
1. Advanced face tracking (iris, blendshapes)
2. Occluder optimization (stencil buffer)
3. Advanced materials (Fresnel, dispersion)
4. WebGPU/WebGL 2.0 optimization
5. AR integration (WebXR)
6. AI-powered fit prediction

Each research area should be explored before making this a production application.

---

*Documentation Version: 1.0*
*Last Updated: 2026-07-13*
*Project: Virtual Try-On for Face Wear*