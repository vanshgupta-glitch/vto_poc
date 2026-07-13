# Fittingbox Technology Analysis Report

## Executive Summary

This report provides a detailed technical analysis of Fittingbox's virtual try-on (VTO) technology, comparing their techniques against our current implementation. Fittingbox is the industry leader in eyewear virtual try-on with 59 international patents, 195,000+ digital frames, and claims of up to 90% conversion rate increase.

**Key Findings:**
- We are missing: Size guarantee with PD measurement, frame removal, lens simulation, face shape analysis
- We are missing: Transmission-based transparency model, depth peeling for multi-layer rendering, HDR environment maps
- We are missing: Light direction estimation, soft shadows computation
- We have similar: Basic PBR materials, face tracking with landmarks

---

## Table of Contents

1. [Technology Overview](#technology-overview)
2. [Rendering Techniques Comparison](#rendering-techniques-comparison)
3. [Face Tracking & Fitting](#face-tracking--fitting)
4. [Material Rendering](#material-rendering)
5. [Advanced Features](#advanced-features)
6. [Business Features](#business-features)
7. [Patent Analysis](#patent-analysis)
8. [Our Current Implementation vs Fittingbox](#our-current-implementation-vs-fittingbox)
9. [Recommendations](#recommendations)

---

## Technology Overview

### Fittingbox Statistics

| Metric | Value |
|--------|-------|
| International Patents | 59 |
| Annual R&D Investment | 30% of revenue |
| Digital Frames | 195,000+ |
| Brands | 1,200+ |
| Frames Processing/Month | 4,000+ |
| Conversion Rate Increase | Up to 90% |
| Engagement Rate | 40% |
| PD Measurement Accuracy | 1mm (70%), 2mm (96%) |

### Core Technology Stack

| Component | Fittingbox Approach |
|-----------|---------------------|
| Face Tracking | Real-time AR + ML |
| Rendering | PBR with custom shader |
| Lighting | HDR Environment + Light Estimation |
| Transparency | Transmission-based model |
| Multi-layer | Depth Peeling variant |
| Platform | Web (Mobile-first) |

---

## Rendering Techniques Comparison

### 1. Physically Based Rendering (PBR)

#### Fittingbox Approach
- Uses PBR principles to model light interaction with materials
- Materials described by: diffuse albedo, specular albedo, surface normals, surface roughness
- Micro-facets model for realistic light diffusion
- Single generic shader handles multiple material types

#### Our Current Implementation
```javascript
// We have basic PBR materials
const mat = new THREE.MeshPhysicalMaterial({
  roughness: 0.25,
  metalness: 0.25,
  clearcoat: 1.0,
  iridescence: 1.0,
  transmission: 0.45,
  // ... other properties
});
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Micro-facets model | Custom implementation | Three.js default | ⚠️ Partial |
| Generic shader | Single shader for all materials | Multiple material functions | ✅ Similar |
| Diffuse materials | Frosted appearance with light scattering | Not implemented | ❌ Missing |

#### Improvement Recommendation
- Research custom micro-facets shader implementation
- Implement diffuse/frosted material rendering
- Consider single unified shader approach

---

### 2. Lighting System

#### Fittingbox Approach
- **HDR Environment Maps** - High dynamic range for realistic reflections
- **Light Direction Estimation** - Estimates principal light direction by fitting parametric reflection model (Lambertian) to face surface normals and pixel intensities
- **Soft Shadows** - Computes realistic soft shadows using estimated light source area
- **Tone Mapping** - Photographic tone-mapping operators for HDR to LDR compression

#### Our Current Implementation
```javascript
// Fixed lighting setup
const key = new THREE.DirectionalLight(0xffffff, 2.0);
key.position.set(-2, 2.5, 4);

const fill = new THREE.DirectionalLight(0xc8d8ff, 0.65);
const rim = new THREE.DirectionalLight(0xffffff, 1.0);

// Environment map
const room = new RoomEnvironment();
scene.environment = pmrem.fromScene(room, 0.02).texture;
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| HDR Environment | Synthetic HDR | RoomEnvironment (basic) | ❌ Needs upgrade |
| Light Direction Estimation | Dynamic from face analysis | Static positions | ❌ Missing |
| Soft Shadows | Computed from light area | PCFSoftShadowMap (fixed) | ❌ Missing |
| Tone Mapping | Photographic operators | ACESFilmic only | ⚠️ Partial |

#### Improvement Recommendation
- [ ] Implement HDR environment map (HDRI)
- [ ] Research light direction estimation algorithm
- [ ] Implement adaptive soft shadow computation
- [ ] Add multiple tone mapping options

---

### 3. Transparent Material Rendering

#### Fittingbox Approach
- **Problem**: Alpha blending is easy but not realistic
- **Solution**: Transmission-based model that correctly handles:
  - Reflections on transparent surfaces
  - Background refraction
  - Tinted lens colors

> "Replaced simple Alpha Blending with a transmission-based model that correctly takes reflections and background into account and makes justice to these tinted lenses colour."

#### Our Current Implementation
```javascript
// Basic transmission
const mat = new THREE.MeshPhysicalMaterial({
  transparent: true,
  opacity: 0.24,
  transmission: 0.45,
  thickness: 0.035,
  ior: 1.52,
});
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Transmission | Full transmission model | Basic Three.js transmission | ⚠️ Partial |
| Background handling | Correct refraction | Not handled | ❌ Missing |
| Crystal frames | Proper rendering | Not optimized | ❌ Missing |
| Tinted lenses | Accurate color | Basic opacity | ⚠️ Partial |

#### Improvement Recommendation
- Research full transmission-based rendering
- Implement background refraction through lenses
- Optimize for crystal/acetate frame materials

---

### 4. Multi-Layer Rendering (Depth Peeling)

#### Fittingbox Approach
- **Problem**: Complex designs with multiple layers (e.g., temples over lenses, frame layers)
- **Solution**: Depth Peeling variant
  - Slices objects into multiple layers
  - Renders each layer back-to-front
  - Automated in real-time based on viewpoint
  - Per-pixel composition
  - No manual 3D asset intervention needed

> "Contrary to other methods that require human intervention when authoring the 3D asset, this is done automatically, in real-time, based on the current viewpoint, and importantly for every pixel."

#### Our Current Implementation
```javascript
// Manual render order
glasses.renderOrder = 3;
occluder.renderOrder = 2;
shadowSprite.renderOrder = 1;
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Depth Peeling | Automatic multi-layer | Manual renderOrder | ❌ Missing |
| Real-time adaptation | Viewpoint-based | Static renderOrder | ❌ Missing |
| Per-pixel composition | Yes | No | ❌ Missing |
| Auto-layer detection | Automatic | Manual | ❌ Missing |

#### Improvement Recommendation
- [ ] Implement depth peeling for multi-layer rendering
- [ ] Research GPU-based depth peeling techniques
- [ ] Handle temple-frame-lens composition automatically

---

## Face Tracking & Fitting

### 1. Face Tracking Technology

#### Fittingbox Approach
- Real-time face detection using AR + ML
- Calculates face dimensions from facial feature points
- Instant detection and tracking

#### Our Current Implementation
```javascript
// MediaPipe FaceMesh with 468 landmarks
const detector = await faceLandmarksDetection.createDetector(
  faceLandmarksDetection.SupportedModels.MediaPipeFaceMesh,
  { runtime: "mediapipe", refineLandmarks: true }
);
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Detection Speed | Instant | ~15-25ms | ⚠️ Acceptable |
| Accuracy | High (patented) | MediaPipe default | ⚠️ May differ |
| Face dimensions | Full calculation | Basic width/height | ⚠️ Partial |

---

### 2. Size Guarantee (Pupillary Distance)

#### Fittingbox Approach
**Three options for face size determination:**

| Option | Description | Accuracy | Integration |
|--------|-------------|----------|--------------|
| 1 (Default) | General PD average stats | Statistical | None required |
| 2 | Gender-based PD stats | More precise | Gender input needed |
| 3 | Known PD | Perfect | PD input required |

**PD Statistics:**
- Default: 63mm
- Male average: 64mm
- Female average: 62mm

**Accuracy Claims:**
- 1mm accuracy: 7 out of 10 measurements
- Within 2mm: 96% of cases

#### Our Current Implementation
```javascript
// Face width calculation only
const faceWidthWorld = leftWorld.distanceTo(rightWorld);
const desiredFrameWidth = faceWidthWorld * FRAME_WIDTH_TO_FACE_WIDTH;
```

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| PD measurement | Full implementation | Not implemented | ❌ Missing |
| Size guarantee | 1mm/2mm accuracy claims | No guarantee | ❌ Missing |
| Gender-based scaling | Yes | No | ❌ Missing |
| User info API | setUserInfo() | Not implemented | ❌ Missing |

#### Improvement Recommendation
- [ ] Implement PD measurement from face landmarks
- [ ] Add setUserInfo() API for gender/PD input
- [ ] Implement size guarantee algorithm
- [ ] Create UI for PD input

---

### 3. Frame Removal Technology

#### Fittingbox Approach
- Automatically detects glasses user is currently wearing
- Digitally removes them for smoother VTO experience
- Essential for trying multiple pairs without removing real glasses

#### Our Current Implementation
- NOT IMPLEMENTED

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Real glasses detection | Yes | ❌ Missing | ❌ Missing |
| Digital removal | Yes | ❌ Missing | ❌ Missing |
| Seamless overlay | Yes | ❌ Missing | ❌ Missing |

#### Improvement Recommendation
- [ ] Research real-time object detection for glasses
- [ ] Implement inpainting/background restoration
- [ ] Handle edge cases (partial occlusion)

---

## Material Rendering

### 1. Diffuse/Frosted Materials

#### Fittingbox Approach
- Frosted appearance with light scattering
- Background gets soft look through diffuse material
- Light passes through but with blurred texture

#### Our Current Implementation
- NOT IMPLEMENTED

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Diffuse rendering | Full implementation | ❌ Missing | ❌ Missing |
| Light scattering | Yes | ❌ Missing | ❌ Missing |
| Frosted lenses | Yes | ❌ Missing | ❌ Missing |

---

### 2. Crystal/Acetate Frames

#### Fittingbox Approach
- Transmission-based model handles crystal frames
- Proper reflections and transparency

#### Our Current Implementation
- Basic transmission with Three.js default

#### Gap Analysis
| Aspect | Fittingbox | Our Implementation | Status |
|--------|------------|---------------------|--------|
| Crystal frames | Optimized | Basic | ❌ Needs work |

---

## Advanced Features

### 1. Lens Simulator

#### Fittingbox Features
- Virtual try-on of different tints
- Coatings simulation
- Photochromic lenses (darkens in sun)

#### Our Current Implementation
- 7 preset color variants with fixed opacity/transmission

#### Gap Analysis
| Feature | Fittingbox | Our Implementation | Status |
|---------|------------|---------------------|--------|
| Tint selection | Full | 7 presets | ⚠️ Limited |
| Coatings | AR/Blue light/etc. | No | ❌ Missing |
| Photochromic | Dynamic | No | ❌ Missing |

---

### 2. Face Shape Analysis

#### Fittingbox Features
- Analyzes user's face shape
- Recommends frames matching face shape
- Uses ML for classification

#### Our Current Implementation
- NOT IMPLEMENTED

#### Gap Analysis
| Feature | Fittingbox | Our Implementation | Status |
|---------|------------|---------------------|--------|
| Face shape detection | Yes | ❌ Missing | ❌ Missing |
| Style recommendations | Yes | ❌ Missing | ❌ Missing |

---

### 3. 3D Viewer

#### Fittingbox Features
- Manipulate, zoom, view frames in detail
- 360-degree view
- Multiple angles

#### Our Current Implementation
- Single camera, fixed position

#### Gap Analysis
| Feature | Fittingbox | Our Implementation | Status |
|---------|------------|---------------------|--------|
| 360 view | Yes | No | ❌ Missing |
| Zoom | Yes | No | ❌ Missing |
| Manual rotation | Yes | No | ❌ Missing |

---

### 4. Live & Photo Modes

#### Fittingbox Features
- Live camera try-on
- Upload photo try-on

#### Our Current Implementation
- Live camera only

#### Gap Analysis
| Feature | Fittingbox | Our Implementation | Status |
|---------|------------|---------------------|--------|
| Live mode | Yes | Yes | ✅ Complete |
| Photo mode | Yes | ❌ Missing | ❌ Missing |

---

## Business Features

### 1. Platform Integration

| Platform | Fittingbox Support | Our Implementation |
|----------|-------------------|---------------------|
| Shopify | Yes | No integration |
| Magento | Yes | No integration |
| WordPress/WooCommerce | Yes | No integration |
| Custom API | Yes | No |

### 2. Analytics

| Feature | Fittingbox | Our Implementation |
|---------|------------|---------------------|
| Conversion tracking | Yes | No |
| Engagement metrics | Yes | No |
| A/B testing | Yes | No |

---

## Patent Analysis

### Fittingbox Patents (59 Total)

Key patent areas identified:
1. **Real-time PBR rendering** - Physically accurate glasses rendering
2. **Face tracking** - Accurate facial landmark tracking
3. **PD measurement** - Pupillary distance calculation
4. **Frame removal** - Removing real glasses digitally
5. **Transparency** - Transmission-based rendering
6. **Depth peeling** - Multi-layer composition
7. **Light estimation** - Dynamic lighting from face analysis

### Our Patent Exposure
- Using MediaPipe (Google's IP)
- Using Three.js (MIT license)
- No proprietary patents filed

---

## Our Current Implementation vs Fittingbox

### Feature Comparison Matrix

| # | Feature | Fittingbox | Our Implementation | Priority |
|---|---------|------------|---------------------|----------|
| 1 | Live camera VTO | ✅ | ✅ | - |
| 2 | Photo VTO | ✅ | ❌ | High |
| 3 | Face tracking | ✅ | ✅ | - |
| 4 | PBR rendering | ✅ | ⚠️ Partial | Medium |
| 5 | HDR lighting | ✅ | ❌ | High |
| 6 | Light estimation | ✅ | ❌ | High |
| 7 | Soft shadows | ✅ | ❌ | High |
| 8 | Transmission model | ✅ | ⚠️ Basic | Medium |
| 9 | Depth peeling | ✅ | ❌ | High |
| 10 | Diffuse materials | ✅ | ❌ | Medium |
| 11 | Size guarantee | ✅ | ❌ | High |
| 12 | PD measurement | ✅ | ❌ | High |
| 13 | Frame removal | ✅ | ❌ | Medium |
| 14 | Lens simulator | ✅ | ⚠️ Limited | Medium |
| 15 | Face shape analysis | ✅ | ❌ | Low |
| 16 | 3D viewer | ✅ | ❌ | Low |
| 17 | Color variants | 7 | 7 | - |
| 18 | Multi-model support | 195K+ | 1 | High |
| 19 | Platform integration | Multiple | None | Low |
| 20 | Analytics | ✅ | ❌ | Low |

---

### What We're Doing Well ✅

1. **Real-time face tracking** - MediaPipe provides solid tracking
2. **Basic PBR materials** - Clearcoat, iridescence implemented
3. **Color variants** - 7 options with lens customization
4. **Temple hinge animation** - Unique feature they may not have
5. **Contact shadows** - Sprite-based grounding
6. **Occluders** - Face mesh and nose occluder
7. **Smooth interpolation** - Prevents jitter

### What We Need to Implement 🚨

#### High Priority (MVP)
1. **Photo VTO mode** - Allow uploading photos
2. **HDR Environment maps** - Better reflections
3. **Light direction estimation** - Dynamic lighting
4. **Size guarantee with PD** - Accurate sizing
5. **Multi-model support** - Load different glasses
6. **Depth peeling** - Better multi-layer rendering

#### Medium Priority (Enhanced)
1. **Frame removal** - Remove real glasses
2. **Advanced transmission** - Crystal frame optimization
3. **Diffuse materials** - Frosted lens support
4. **Lens simulator** - More options
5. **Soft shadows** - Adaptive shadow computation

#### Low Priority (Premium)
1. **Face shape analysis** - AI recommendations
2. **3D viewer** - 360-degree view
3. **Platform integrations**
4. **Analytics**

---

## Recommendations

### Immediate Next Steps

1. **Implement HDR Environment**
   ```javascript
   // Research HDRI sources
   // Implement PMREM with custom HDRI
   ```

2. **Add Photo Mode**
   ```javascript
   // Allow image upload
   // Run face detection on static image
   ```

3. **Implement PD Measurement**
   ```javascript
   // Calculate PD from eye landmarks (33, 263)
   // Add setUserInfo() API
   // Scale based on PD
   ```

4. **Multi-Model Support**
   ```javascript
   const GLASSES_MODELS = [...];
   // Load different GLB files
   // Cache loaded models
   ```

### Research Areas

1. **Light Direction Estimation Algorithm**
   - Paper: "Lighting Estimation from Face Images"
   - Use face surface normals + pixel intensities
   - Fit Lambertian reflection model

2. **Depth Peeling Implementation**
   - Multiple render passes
   - Depth texture comparison
   - Layer composition

3. **Frame Removal**
   - Object detection (YOLO/MediaPipe)
   - Image inpainting
   - Edge blending

4. **Diffuse Material Rendering**
   - Subsurface scattering approximation
   - Light blur kernel
   - Background texture modification

---

## Sources

- [Fittingbox - Virtual Try-On for Glasses](https://fittingbox.com/en/glasses-virtual-try-on)
- [Fittingbox - FAQ Eyewear Virtual Try-On](https://fittingbox.com/en/resources/faq-eyewear-virtual-try-on-technology)
- [Fittingbox - Ultra Realistic Renderings](https://fittingbox.com/en/glasses-virtual-try-on/advanced-website/realistic-renderings)
- [Fittingbox - Size Guarantee](https://fittingbox.com/en/glasses-virtual-try-on/advanced-website/size-guarantee)
- [Fittingbox - Technology Expertise](https://fittingbox.com/en/about-us/our-technology)
- [Fittingbox - Expert Talks: Realistic Rendering](https://fittingbox.com/en/resources/blog/expert-talks-realistic-rendering-in-virtual-try-on)
- [Fittingbox - 3D Assets](https://fittingbox.com/en/digital-frames/solutions/3d-assets)
- [Fittingbox - Online PD Measurement](https://fittingbox.com/en/optical-fit/online-pd-measurement-tool)

---

*Report Version: 1.0*
*Analysis Date: 2026-07-13*
*Purpose: Competitive Analysis for VTO Development*