# Cursor Handoff Guide — Option C: Full 50-Simulation Overhaul

> **Repository:** `paulng99/physics_animations` (baseline commit `e6639b8`)  
> **Companion Reference:** [`docs/AUDIT_REPORT.md`](AUDIT_REPORT.md) (exact line numbers, smoke-test metrics, and `[HIGH]`/`[MED]`/`[LOW]` findings for all 50 simulations + `shared/gl-overlay.js`)  
> **Strategy:** **Option C** — Remediate **all 50 standalone HKDSE physics simulations + `shared/gl-overlay.js`** across **8 disjoint Pull Request waves** branching off `main`.

> **Note for Cursor IDE / Cursor Cloud Agent:**  
> Before touching any file in a wave, always read:
> 1. `AGENTS.md`, `DESIGN_SYSTEM.md`, `.cursorrules`, and `shared/i18n.js`
> 2. This guide (`docs/CURSOR_HANDOFF.md`)
> 3. The exact per-file section in `docs/AUDIT_REPORT.md` for every file assigned to the wave

---

## 1. Goal, Scope & Repository Constraints

### Goal
Resolve **every `[HIGH]`, `[MED]`, and `[LOW]` issue** documented in `docs/AUDIT_REPORT.md`:
- Eliminate all startup crashes (all-language crash in `Magnetic_Field_Visualizer.html`; `zh-cn` crashes in `Work_Energy_Power_Analyzer.html`, `Momentum_Collision_Lab.html`, `Projectile_Motion_Graphs.html`).
- Correct all HKDSE physics, vector sign/direction, formula, geometry, and graph inaccuracies.
- Convert frame-rate dependent loops to clamped `dt` + frame-rate independent exponential smoothing.
- Fix all Three.js GPU memory leaks and eliminate per-frame WebGL / 2D canvas buffer thrashing.
- Bring every simulation to HiDPI clarity, guarded `resize` handling, and clean `390×844` mobile UX.
- Achieve full tri-lingual parity (`en` / `zh-hk` / `zh-cn`) via `shared/i18n.js` without clobbering `localStorage.preferred_language`.
- Fix shell markup bugs (`sim-shell` attribute, `<canvas data-gl-host>`), CDN failure guards, and `shared/gl-overlay.js`.

### Scope Rules
- **In scope:** All 50 standalone simulation `.html` files + `shared/gl-overlay.js`.
- **Out of scope (do NOT modify unless explicitly requested):** `index.html`, `seating_plan.html`, `ai_image_generator.html`, `analytics.html`, `practice_questions.js`, `practice_questions_data.js`, `shared/i18n.js`, `shared/sim-shell.css`, `vercel.json`.
- **One PR per Wave, strictly disjoint file sets:** Waves share zero files, so Cursor Cloud Agents may run them sequentially or in parallel off `main` without merge conflicts.
- **No build step / no bundlers:** Keep every simulation a **single-file standalone HTML** using existing CDNs (Tailwind CSS, Three.js r128, MathJax 3 / KaTeX, Google Fonts `Inter`). Do NOT introduce Vite, Webpack, npm, or React.
- **Preserve teaching assets:** Keep all `initPracticeQuestions(...)` hooks, existing unrelated comments, and semantic HKDSE physics colors from `DESIGN_SYSTEM.md`:
  - Force (**F**): Red `#DC2626` (`0xdc2626`)
  - Velocity (**v**) / Current (**I**): Green `#16A34A` (`0x16a34a`)
  - Acceleration (**a**): Purple `#9333EA` (`0x9333ea`)
  - Magnetic Field (**B**): Amber/Orange `#D97706` (`0xd97706`)
  - Displacement/Position: Slate `#475569` (`0x475569`)

---

## 2. Non-Negotiable Engineering Requirements (Definition of Done)

Every file edited in any wave **must satisfy all 6 requirements below** before opening the wave's PR.

### Req 1 — HKDSE Physics & Visual Fidelity
- Fix **every** `[HIGH]`, `[MED]`, and `[LOW]` finding listed under the file's section in `docs/AUDIT_REPORT.md`.
- Verify formulas, signs, and 3D directions against the HKDSE Physics syllabus (e.g., Fleming's Left-Hand Rule, Right-Hand Grip Rule, Lenz's Law, Real-is-Positive lens convention, Snell's Law & TIR, `KE_max = hf − φ`, `pV = nRT`, `v ∝ √T`, `J = ∫F dt`, `Δy = λD/a`, `d sin θ = nλ`, `θ ≈ 1.22 λ/d`, `P_loss = I²R`).
- Check **slider extremes** (`min`, `max`, `u = f`, `v = 0`, `I = 0`, `R = 0`, `u₁ ≤ u₂`, `vb = ub`, `n₁ ≤ n₂`, `a ≥ d`, `|sin β| < 1e-6`, large Bessel `x > 25`) — zero `NaN`, zero `Infinity` crashes, zero unphysical negative kinetic energy/flux, zero clipped or overlapping visuals.
- Verify **Reset** restores defaults, clears trails/particles/pending `setTimeout`s, restores Pause/Play state and button text, and silences audio cues when paused/reset.

### Req 2 — Frame-Rate Independence & Loop Hygiene
- Never advance simulation motion with raw constants (`+= 0.016`, `+= 1/60`, `* 0.08`, `* 0.98`).
- Start loops with `requestAnimationFrame(animate)` (never `animate()` directly with `ts = undefined`).
- Initialize `lastTs` lazily on the first frame and clamp `dt` to **`[0, 0.05]` seconds**.
- Replace fixed per-frame lerp factors `val += (target - val) * alpha` with `1 - Math.exp(-k * dt)`, and drag `* 0.98` with `Math.pow(0.98, dt * 60)`.
- Ensure Pause actually pauses physics, particles, wheels, timers, audio, and detector noise; Reset/Resume must reset `lastTs = null` so no time jump occurs.
- Never start duplicate `requestAnimationFrame` loops on reset or mode change (guard with an `rafId` or single persistent loop).

### Req 3 — Three.js GPU Memory Hygiene & Performance
- Never allocate `SphereGeometry`, `BoxGeometry`, `BufferGeometry`, `Material`, `CanvasTexture`, or `THREE.ArrowHelper` inside `animate()` without reusing/pooling or disposing.
- Reuse shared geometries/materials across spawned particles/sparks/photons/neutrons/bubbles; update `BufferGeometry` positions in place (`attr.needsUpdate = true`) instead of calling `setFromPoints()` every frame.
- **CRITICAL Three.js r128 Gotcha:** `THREE.ArrowHelper` internally references static shared `_lineGeometry` and `_coneGeometry`. **Never call `.geometry.dispose()` on `ArrowHelper` children** (it breaks all remaining arrows in the scene). Instead, either create `ArrowHelper`s once and update `.visible`, `.position`, `.setDirection()`, `.setLength()` in place, or only dispose their per-instance `line.material` and `cone.material`.
- Never call `renderer.setSize(w, h, false)` every frame; resize only on `window` `resize` (or compare against `Math.round(w * dpr)`).
- Never reassign 2D `canvas.width` / `canvas.height` every frame; resize only when CSS size or `dpr` changes.
- Cache expensive 2D chart curves (e.g., daily solar curve, HR evolutionary track, static graphs) and redraw only when state/size/language changes.

### Req 4 — HiDPI, Resize & Mobile UX (`390×844` DPR 2)
- WebGL: call `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));` in `initThree()`, plus a guarded `window.addEventListener('resize', ...)` handler.
- 2D canvases (charts, level diagrams, circuits, wave plots): size from CSS box × `Math.min(window.devicePixelRatio || 1, 2)` via a resize-on-change helper with a zero-size guard (`w > 0 && h > 0`). Give mobile canvases responsive height so labels never shrink to ~3–4 px.
- Add `touch-action: none` on interactive 3D containers and `{ passive: false }` on `wheel` listeners that call `preventDefault()`.
- **Zero horizontal overflow (`scrollWidth <= clientWidth`) at `390×844`.**
- Fixed-width floating panels (`w-80`, `w-96`) must become responsive/collapsible on narrow screens; camera hints must not collide with bottom-left legends on `< 480px` (`hidden sm:block` or repositioned); overlay pills get `pointer-events-none`.
- Range sliders should remain comfortable to drag on touch screens (recommended `min-h-[44px]` touch target wrapper/input where layout permits).
- Never trap `initPracticeQuestions(...)` off-screen with `body { overflow: hidden }` (see `CRO_Wave_Simulation.html`).

### Req 5 — Full Tri-Lingual i18n (`en` / `zh-hk` / `zh-cn`)
- Every simulation must support all three canonical languages used by `shared/i18n.js`: **`en`**, **`zh-hk` (`繁`)**, and **`zh-cn` (`简`)**, with all three switcher buttons visible and properly highlighted via `PhysicsI18n.matchButton(btn.dataset.lang, currentLang)`.
- Always call `PhysicsI18n.aliasKeys(translations)` immediately after `const translations = { ... }`, resolve active strings via `PhysicsI18n.resolve(translations, currentLang)` with fallback to `translations.en`, and update `<html lang>` using `PhysicsI18n.htmlLang(currentLang)`.
- **Never overwrite `localStorage.preferred_language` on initial boot** (never call `PhysicsI18n.set(...)` inside startup fallback paths).
- Check lowercase `'zh-cn'` / `'zh-hk'` (never uppercase `'zh-CN'` or legacy `'zh'`/`'cn'` whitelists).
- Preserve stateful button labels on language switch (e.g., if paused, keep `"Resume"` / `"繼續"` / `"继续"` rather than resetting to `"Pause"`).
- Localize **all** visible text: `<option>` elements, legend badges, formula notes, dynamic status strings, unit labels, Chart.js labels, 2D canvas labels, 3D sprite labels, modal text, and error/alert strings.
- Do **not** leave raw `$...$` LaTeX in DOM updates — either use HTML `<sub>`/`<sup>`/Unicode or re-call `MathJax.typesetPromise([el])` (and never let MathJax pair literal currency `$` like `HK$1.3` with `HK$27`).
- Use accurate HK Traditional (`繁`) physics terminology in `zh-hk` (e.g. `德布羅意`, not Simplified `德布罗意`) and proper Mainland Simplified (`简`) in `zh-cn`.

### Req 6 — Shell Markup & CDN Failure Resilience
- `sim-shell` must be inside `class="... sim-shell"`, **never** written as a bare HTML attribute.
- `data-gl-host` must sit on a wrapper `<div>` / `<article>` containing `<canvas>`, **never** on `<canvas>` itself (browsers do not render elements appended inside `<canvas>`).
- Never run top-level `new THREE.Scene()`, `new THREE.Vector3()`, `new THREE.Raycaster()`, etc. before checking `typeof THREE !== 'undefined'`. Initialize them inside `initThree()` and guard with `PhysicsGlOverlay.checkThree()` / `try-catch` so CDN failures degrade cleanly.
- Guard optional CDN globals (`window.katex`, `window.MathJax`, `window.Chart`).
- Ensure every simulation has a working Back to Home / Topics link.

---

## 3. Reusable Golden Code Patterns

Copy these patterns directly into each standalone HTML file (keep each file self-contained; do not create new external JS dependencies).

### Pattern A — Clamped `dt` Loop & Exponential Smoothing
```js
let lastTs = null;
let rafId = null;

function damp(current, target, lambda, dt) {
  return current + (target - current) * (1 - Math.exp(-lambda * dt));
}

function animate(ts) {
  rafId = requestAnimationFrame(animate);
  if (lastTs === null) { lastTs = ts; return; }
  const dt = Math.max(0, Math.min(0.05, (ts - lastTs) / 1000));
  lastTs = ts;

  if (state.running) {
    // advance physics/particles using dt
  }
  // smooth visual indicators using damp(cur, tgt, k, dt)
  renderer.render(scene, camera);
}

// Start loop via rAF (never call animate() directly with undefined ts)
rafId = requestAnimationFrame(animate);

// On Reset / Resume:
// lastTs = null;
```

### Pattern B — Canonical `shared/i18n.js` Tri-Lingual Setup
```js
const translations = {
  en: { /* ... */ },
  'zh-hk': { /* ... */ },
  'zh-cn': { /* ... */ }
};
if (window.PhysicsI18n) PhysicsI18n.aliasKeys(translations);

let currentLang = window.PhysicsI18n ? PhysicsI18n.get() : 'en';

function t(key) {
  const bundle = window.PhysicsI18n
    ? PhysicsI18n.resolve(translations, currentLang)
    : (translations[currentLang] || translations.en || {});
  if (bundle && bundle[key] !== undefined) return bundle[key];
  return (translations.en && translations.en[key] !== undefined) ? translations.en[key] : key;
}

function setLanguage(lang, persist = true) {
  currentLang = window.PhysicsI18n ? PhysicsI18n.normalize(lang) : (lang || 'en');
  if (persist && window.PhysicsI18n) PhysicsI18n.set(currentLang);
  document.documentElement.lang = window.PhysicsI18n
    ? PhysicsI18n.htmlLang(currentLang)
    : (currentLang === 'zh-hk' ? 'zh-HK' : currentLang === 'zh-cn' ? 'zh-CN' : 'en');

  document.querySelectorAll('[data-i18n]').forEach((el) => {
    const val = t(el.getAttribute('data-i18n'));
    if (el.hasAttribute('data-i18n-html')) el.innerHTML = val;
    else el.textContent = val;
  });

  document.querySelectorAll('.lang-btn').forEach((btn) => {
    const active = window.PhysicsI18n
      ? PhysicsI18n.matchButton(btn.dataset.lang, currentLang)
      : btn.dataset.lang === currentLang;
    btn.classList.toggle('bg-blue-600', active);
    btn.classList.toggle('text-white', active);
    btn.classList.toggle('bg-slate-100', !active);
    btn.classList.toggle('text-slate-700', !active);
  });

  // Restore stateful controls (Pause/Resume, Start/Stop Light, etc.)
  // Refresh Chart.js / 2D canvas / 3D sprite labels & re-typeset MathJax if needed
}

// On DOMContentLoaded: init Three/DOM FIRST, then:
setLanguage(currentLang, false); // NEVER overwrite localStorage on boot!
```

### Pattern C — Safe Recursive Three.js Disposal (r128 `ArrowHelper`-Safe)
```js
function disposeMaterial(mat) {
  if (!mat) return;
  const list = Array.isArray(mat) ? mat : [mat];
  list.forEach((m) => {
    if (!m) return;
    if (m.map && typeof m.map.dispose === 'function') m.map.dispose();
    if (typeof m.dispose === 'function') m.dispose();
  });
}

function disposeObject(obj, opts = {}) {
  const sharedGeos = opts.sharedGeos || new Set();
  const sharedMats = opts.sharedMats || new Set();
  obj.traverse((child) => {
    // In Three.js r128, ArrowHelper shares static _lineGeometry / _coneGeometry
    const isArrowPart = child.parent && child.parent.isArrowHelper;
    if (child.geometry && !isArrowPart && !sharedGeos.has(child.geometry)) {
      child.geometry.dispose();
    }
    if (child.material) {
      const mats = Array.isArray(child.material) ? child.material : [child.material];
      mats.forEach((m) => {
        if (m && !sharedMats.has(m)) disposeMaterial(m);
      });
    }
  });
}

function clearGroup(group, opts) {
  while (group.children.length > 0) {
    const child = group.children[0];
    group.remove(child);
    disposeObject(child, opts);
  }
}
```
*Best practice for arrows updated every frame:* Create `ArrowHelper` instances once in `initThree()` and update them in place:
```js
arrow.visible = len > 1e-3;
if (arrow.visible) {
  arrow.position.copy(origin);
  arrow.setDirection(dirNorm);
  arrow.setLength(len, Math.min(headLen, len * 0.4), headWidth);
}
```

### Pattern D — HiDPI 2D Canvas Helper (Resize-on-Change Only)
```js
function fitCanvas(canvas, ctx) {
  const rect = canvas.getBoundingClientRect();
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const cssW = Math.max(1, Math.round(rect.width));
  const cssH = Math.max(1, Math.round(rect.height));
  const targetW = Math.round(cssW * dpr);
  const targetH = Math.round(cssH * dpr);
  const resized = canvas.width !== targetW || canvas.height !== targetH;
  if (resized) {
    canvas.width = targetW;
    canvas.height = targetH;
  }
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  return { w: cssW, h: cssH, dpr, resized };
}
```

### Pattern E — Guarded WebGL Init & Resize
```js
let scene, camera, renderer, container;

function initThree() {
  if (typeof THREE === 'undefined') {
    if (window.PhysicsGlOverlay && PhysicsGlOverlay.showError) PhysicsGlOverlay.showError();
    return false;
  }
  container = document.getElementById('three-container'); // or canvas wrapper
  if (!container) return false;
  const w = Math.max(1, container.clientWidth);
  const h = Math.max(1, container.clientHeight);
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.setSize(w, h);
  // ...
  if (window.PhysicsGlOverlay && PhysicsGlOverlay.ready) PhysicsGlOverlay.ready();
  return true;
}

function onResize() {
  if (!camera || !renderer || !container) return;
  const w = container.clientWidth;
  const h = container.clientHeight;
  if (w <= 0 || h <= 0) return;
  camera.aspect = w / h;
  camera.updateProjectionMatrix();
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.setSize(w, h);
}
window.addEventListener('resize', onResize);
```
*Shell markup checklist:*
```html
<section class="... sim-shell">
  <div class="relative h-[340px] sm:h-[460px] rounded-2xl overflow-hidden touch-none" data-gl-host>
    <canvas id="sceneCanvas" class="w-full h-full block"></canvas>
  </div>
</section>
```

---

## 4. Option C Execution Roadmap (8 Disjoint Waves = 50 Sims + Shared)

| Wave | Branch Name | Files | Focus | Status |
| :--- | :--- | :---: | :--- | :---: |
| **Wave 1** | `fix/wave-1-crashes-tier1` | 8 sims + `shared/gl-overlay.js` | All 4 startup crashes, all Tier 1 (1/5), shared topic map | `[ ]` |
| **Wave 2A** | `fix/wave-2a-optics-waves` | 6 sims | Tier 2 Optics & Waves | `[ ]` |
| **Wave 2B** | `fix/wave-2b-em-circuits` | 5 sims | Tier 2 Electromagnetism & Circuits | `[ ]` |
| **Wave 2C** | `fix/wave-2c-mechanics-thermal` | 6 sims | Tier 2 Mechanics & Thermal | `[ ]` |
| **Wave 2D** | `fix/wave-2d-atomic-nuclear` | 5 sims | Tier 2 Atomic & Nuclear | `[ ]` |
| **Wave 3A** | `fix/wave-3a-mechanics-energy` | 7 sims | Tier 3 Mechanics, Thermal, Energy & Astronomy | `[ ]` |
| **Wave 3B** | `fix/wave-3b-waves-em-nuclear` | 11 sims | Tier 3 Waves, Optics, EM & Nuclear | `[ ]` |
| **Wave 4** | `fix/wave-4-tier4-polish` | 2 sims | Tier 4 final polish | `[ ]` |
| **Total** | — | **50 sims + 1 shared** | **100% repository coverage, zero file overlap** | — |

---

### Wave 1 — Startup Crashes, Tier 1 & Shared Shell (`fix/wave-1-crashes-tier1`)
**Files (9 total — 8 sims + `shared/gl-overlay.js`):**
1. `shared/gl-overlay.js` — Fix L70 (`Refraction_Critical_Angle_TIR.html` → `'optics'`), add `astronomy` to `TOPIC_BACK` (`index.html#astronomy`), add `'Stellar_Evolution_HR_Diagram.html': 'astronomy'` to `FILE_TOPIC`.
2. `Magnetic_Field_Visualizer.html` — Init order crash fix (`probeMesh`), horseshoe air-gap mask & N-pole seeding into gap, recursive `clearGroup`, dynamic visibility grid, checkbox refresh, legend color alignment, `dt`, i18n.
3. `Convex_Lens_3D.html` — Glass lens scaling/rotation fix, `u = f` parallel emerging rays, virtual Ray 2 dashed trace + copy alignment, `PhysicsI18n.aliasKeys`/`resolve`/`matchButton` + dynamic text, `setPixelRatio` + `resize`, texture/geometry disposal, magnification sign/AI tutor accuracy, `dt` + `intersectPlane` guard.
4. `Current_Balance_3D.html` — Perpendicular `B` vs `I` (poles on ±X) + verify Fleming's left-hand rule, invert `targetFrameRot` & clamp, `forceAtP = force` (nonzero balance reading!), style `-webkit-slider-thumb`, align rails/yoke/poles, `dt`, responsive/collapsible panel, modal formula i18n.
5. `Lorentz_Force_3D.html` — Fix rail `BoxGeometry(railLength, 0.2, 0.2)`, replace antiparallel lerp trap with quaternion slerp or signed length, coerce `Number(...)` for `dat.GUI` strings, fix side-view "Into Screen" direction, stop per-frame `updatePhysics()` & dispose resources, collapsible mobile panel + Back to Home link + `setPixelRatio` + `dt` + window-bound drag.
6. `Photoelectric_Effect.html` — Fix inverted `freqToColor()`, align `KE = 0` axis + raise `f` slider max to `≥ 18×10¹⁴ Hz` for Pt + clamp solid line to `f ≥ f₀`, always emit electrons when `hf ≥ φ` with `v ∝ √KE`, calibrate retarding acceleration so stopping hits at `V = -KE_max/e`, fix photocurrent curve & relabel slider "Collector Voltage (V)", `dt` + pool/dispose particles, preserve toggle/MathJax in `setLanguage()`, `zh-cn`, DPR graph.
7. `Work_Energy_Power_Analyzer.html` — Fix `zh-cn` startup crash + add `zh-cn`, loop cargo box linearly in `+x` without spinning, remove misleading `a / Power` arrow & label energy meters consistently, `dt` + resize-on-change, `class="... sim-shell"` + wrapper `data-gl-host` + `THREE` guard, localize Formula Bank.
8. `Momentum_Collision_Lab.html` — Fix `zh-cn` startup crash + add `zh-cn` + `legend.v`, handle non-colliding `u₁ ≤ u₂`, fix cart Y (`0.12`) & wheel axle (`rotation.x = Math.PI/2`) & pause guard, exact sub-frame collision contact fraction, lazy `lastTs` + clamp `dt >= 0`, Reset restores sliders/type, i18n + responsive height.
9. `Projectile_Motion_Graphs.html` — Fix `zh-cn` startup crash + add `zh-cn`, align `pathLine` to `Math.max(pos.y, 0) + 0.85`, dynamic world/fog/camera scaling for Moon gravity & high `u`, centralize Reset to clear trail/pause & reset `lastFrame = 0`, resize-on-change 2D canvases, `dt` ball spin, localize `(constant)`.

**Wave 1 Physics Spot-Check:**
- `Magnetic_Field_Visualizer.html`: 0 page errors on load; horseshoe gap shows uniform lines from N to S.
- `Convex_Lens_3D.html`: At `u = f`, rays emerge parallel; at `u < f`, both dashed back-traces intersect at virtual image; `繁`/`简` work.
- `Current_Balance_3D.html`: Default & all 3 presets show positive gram readings; slider thumb visible in Chrome.
- `Lorentz_Force_3D.html`: Toggling current/B direction reverses Force arrow cleanly 180°; 0 horizontal overflow at `390×844`.
- `Photoelectric_Effect.html`: Red is low `f`, violet is high `f`; Pt emits above `15.35×10¹⁴ Hz`; negative collector voltage slows/turns back electrons.
- `Work_Energy_Power_Analyzer.html`, `Momentum_Collision_Lab.html`, `Projectile_Motion_Graphs.html`: Zero crashes when booting directly with `localStorage.preferred_language = 'zh-cn'`.

---

### Wave 2A — Tier 2 Optics & Waves (`fix/wave-2a-optics-waves`)
**Files (6):**
1. `Concave_Lens_3D.html`
2. `Primary_Colour_3D.html`
3. `Refraction_Critical_Angle_TIR.html`
4. `Youngs_Double-Slit_Experiment.html`
5. `Standing_Waves_Resonance.html`
6. `CRO_Wave_Simulation.html`

**Wave 2A Physics Spot-Check:**
- `Concave_Lens_3D.html`: `繁`/`简` work; AI text never says "inverted"; `u` formatted `.toFixed(1)`.
- `Primary_Colour_3D.html`: Spotlights face screen, cones widen away from lamps, distinct R/G/B/Yellow/Cyan/Magenta/White overlap zones visible.
- `Refraction_Critical_Angle_TIR.html`: Incident ray enters from upper-left meeting `(0,0,0)`; fiber mode obeys Snell's law & TIR condition; partial reflection shown when `n₁ ≠ n₂`; Back link points to Optics.
- `Youngs_Double-Slit_Experiment.html`: 3D probe sphere tracks the purple dashed line on the same side & scale; no ray passes through central barrier; MathJax renders `\Delta y`.
- `Standing_Waves_Resonance.html`: Fixed ends & red Node markers remain strictly stationary; red curve dot sits directly on the normalized multi-harmonic curve.
- `CRO_Wave_Simulation.html`: `15 V` / `20 V` presets fit inside graticule; zero literal `($V_p$)`; Practice Questions reachable by scrolling on desktop and mobile.

---

### Wave 2B — Tier 2 Electromagnetism & Circuits (`fix/wave-2b-em-circuits`)
**Files (5):**
1. `AC_Generator.html`
2. `Domestic_Electricity_Safety_Board.html`
3. `Force_on_Conductor.html`
4. `Magnetic_Effect_Current.html`
5. `Transformer_Power_Transmission.html`

**Wave 2B Physics Spot-Check:**
- `AC_Generator.html`: Rotation axis perpendicular to B; coil perpendicular to B at `θ = 0°` (`ε = 0`) and parallel at `θ = 90°` (max `|ε|`); dot stays on sine wave past first sweep; slip rings clear S pole.
- `Domestic_Electricity_Safety_Board.html`: No earth current in normal mode; un-earthed shock (~0.2 A) does not blow 13 A fuse; tripped fuse/MCB zeroes steady-state current/voltage/sparks; neutral/earth particles return `-X`; person arm reaches toward appliance.
- `Force_on_Conductor.html`: Motor rotates in torque direction with commutator reversal every 180°; negative charge orbits opposite to positive charge and drifts steadily along B; `Q` and `v` displayed in charge view.
- `Magnetic_Effect_Current.html`: Reversing coil/solenoid current flips particle circulation AND B/N/S consistently; straight-wire B arrows move head-first; coil B arrows stay centered.
- `Transformer_Power_Transmission.html`: Fixed sending power (`I = P_send/Vs`, `P_loss = I²R`, `P_deliv = max(0, P_send − P_loss)`); pylon does not spin; no HiDPI `setSize` loop.

---

### Wave 2C — Tier 2 Mechanics & Thermal (`fix/wave-2c-mechanics-thermal`)
**Files (6):**
1. `Bullet_Pumpkin_Momentum.html`
2. `Evaporation_vs_Boiling.html`
3. `Gas_Laws_Simulator.html`
4. `Impulse_Force_Time_Graph.html`
5. `Inclined_Plane_Newtons_Laws.html`
6. `Skydiving_Terminal_Velocity.html`

**Wave 2C Physics Spot-Check:**
- `Bullet_Pumpkin_Momentum.html`: Impulse arrow renders (no `NaN` from `r.mb`); `vb <= ub` enforced; `m_b`/`u_b`/`v_b` subscripts correct; single exit debris burst; `legend.*` keys present.
- `Evaporation_vs_Boiling.html`: Chinese users stay in Chinese on load; vapour rises/recycles without falling through beaker; visible evaporation at 30 °C; liquid stays inside cylindrical radius.
- `Gas_Laws_Simulator.html`: `pV/T` stays strictly constant across full slider ranges in all 3 modes; molecular speed scales `∝ √T` (not `T` or `T²`).
- `Impulse_Force_Time_Graph.html`: Cart motion matches integrated `v(t) = u + (1/m)∫F dt` and never clips wall; `Δt = 20 ms` rectangular pulse integral matches exact `F × Δt`; actual F–t curve or `|F(t)|/F_peak` bar shown; wheels properly oriented & stop when paused.
- `Inclined_Plane_Newtons_Laws.html`: Block sits atop the ramp and slides DOWN when `uy = -sin θ`; zero arrows hidden at equilibrium; stops cleanly on zero-crossing; trail preserved while paused.
- `Skydiving_Terminal_Velocity.html`: Landing challenge is solvable (`CHUTE_AREA` / `SAFE_LAND_V`); `a–t` graph displays negative deceleration spike on canopy open; smooth inflation without Euler bounce; Reset preserves challenge upwind `state.x = -28`; history x-axis starts at `hist[0].t`.

---

### Wave 2D — Tier 2 Atomic & Nuclear (`fix/wave-2d-atomic-nuclear`)
**Files (5):**
1. `Bohr_Model.html`
2. `Emission_Absorption_Spectrum.html`
3. `Radioactive_Source_Range_and_Penetration.html`
4. `Random_Nature_Radioactive_Decay.html`
5. `Rutherford_Scattering.html`

**Wave 2D Physics Spot-Check:**
- `Bohr_Model.html`: Levels spaced proportionally to `−13.6/n²`; `#eSlider` reaches `0.17 eV` (`n = 5 → 6`); orbital speed decreases monotonically with `n`; Mission 4 unlocks absorption after completion.
- `Emission_Absorption_Spectrum.html`: Rainbow aligns with `[pad, w − pad]` matching dark lines; arrows point up in absorption mode; mystery gas round hides level labels; Compare mode offsets 3D objects; zero photon GPU leaks; verify mobile `ZERO_CANVAS` smoke flag is gone.
- `Radioactive_Source_Range_and_Penetration.html`: Constant source emission attenuated once by air & once by slab via segment-crossing check (no α tunneling through 1 mm paper, no 20 cm α air travel); realistic β/γ Al attenuation; Pause freezes particles & counts; no source/detector overlap at `d = 1 cm`.
- `Random_Nature_Radioactive_Decay.html`: `flashes` leak eliminated; count rate coupled to `N` (`A = λN`); cumulative mean across all trials (not last 12); stationary GM tube; no uncancelled `setTimeout`s; Reset restores condition select.
- `Rutherford_Scattering.html`: Pure `kZ/r²` Coulomb repulsion (no `1/b` factor) with `v₀ ∝ √E`; gold foil rotated `rotation.y = Math.PI/2`; backscattered `>90°` counter increments accurately; wider impact parameter beam; Velocity Verlet / RK4 fixed sub-steps; Reset cancels Burst timers; pooled/shared particles.

---

### Wave 3A — Tier 3 Mechanics, Thermal, Energy & Astronomy (`fix/wave-3a-mechanics-energy`)
**Files (7):**
1. `Ball_and_String_Simulator.html`
2. `Building_Heat_Gain_Air_Conditioner_3D.html`
3. `Force_Vector_Addition.html`
4. `Newtons_Cannon_Satellite_Orbits.html`
5. `Simple_Harmonic_Motion.html`
6. `Solar_Panel_Power_3D.html`
7. `Stellar_Evolution_HR_Diagram.html`

**Wave 3A Physics Spot-Check:**
- `Ball_and_String_Simulator.html`: Post-release speed displays `state.vel.length()`; paused slider updates `state.vel`; `stringLine` updated in place; `orbitRing` material reused/disposed.
- `Building_Heat_Gain_Air_Conditioner_3D.html`: `HK$1.3/kWh` and `HK$27` never mangled by MathJax; cooling arrows track `qTotal` and fan tracks `qRej`; materials disposed in `buildEnvelope()`.
- `Force_Vector_Addition.html`: Labeled `+x`/`+y` floor axes; no spurious arrowheads on zero components; `'—'` angle when `R ≈ 0`; `ArrowHelper`-safe disposal; `dt` HTT lerp.
- `Newtons_Cannon_Satellite_Orbits.html`: Barrel points along `+Y`; periapsis `rp < R_EARTH` classified as suborbital (`T = '—'`); equatorial spin matches GEO `SIDEREAL_DAY`; `ts` slider preserves preset `v`/`h`; scaled/offset `F` & `a` arrows; no raw `$...$` every frame.
- `Simple_Harmonic_Motion.html`: All 4 dots stay glued to waves across cycles; Energy axis drawn at `E = 0` (`h - pad.b`); `（守恆）` localized; resize-on-change across all 5 canvases.
- `Solar_Panel_Power_3D.html`: `panelGroup.updateMatrixWorld(true)` called right after rotation change so all 9 rays strike the panel immediately on load and while paused; cached daily curve.
- `Stellar_Evolution_HR_Diagram.html`: `#hr-canvas` fits strictly inside card padding; mini-challenge hides target star until graded & clears after grading; Stefan–Boltzmann `R` consistency & separate Black Hole remnant annotation.

---

### Wave 3B — Tier 3 Waves, Optics, EM & Nuclear (`fix/wave-3b-waves-em-nuclear`)
**Files (11):**
1. `Beats.html`
2. `Diffraction_Grating.html`
3. `Doppler_Effect.html`
4. `Electrostatics_Field_Explorer.html`
5. `EM_Induction_Falling_Plate.html`
6. `Motor_Effect_3D.html`
7. `Nuclear_Fission_Chain_Reaction.html`
8. `Radioactive_Decay_Half_Life.html`
9. `Rayleigh_Criterion_3D.html`
10. `RC_Circuit.html`
11. `Ripple_Tank.html`

**Wave 3B Physics Spot-Check:**
- `Beats.html`: Web Audio uses `audioBase + f1` / `audioBase + f2` (`audioScale = 1`) with gains scaled by `A₁`/`A₂`; pause/reset mutes audio; adaptive sample count avoids aliasing at small `f_b`.
- `Diffraction_Grating.html`: 3D rays and screen texture use identical mapping for all orders including `n = ±12`; graph guards `Math.abs(Math.sin(beta)) < 1e-6` and samples exact maxima; `n` labels clear bottom degree bar; materials disposed.
- `Doppler_Effect.html`: Source/observer recycle or scroll so emitted wavefronts stay shifted (never pinned concentric circles); invalid `vs ≥ v` / `vo ≥ v` mutes audio.
- `Electrostatics_Field_Explorer.html`: Negative-charge polylines reversed so particles flow **into** negative charges; `qSlider step="0.1"` preserves `2.5 μC` "Like" neutral point; `ArrowHelper`-safe disposal; scaled `eArrow`/`fArrow`.
- `EM_Induction_Falling_Plate.html`: Clamped `dt`, `displayY` initialized at top release height; visible `W, X, Y, Z` corner sprites; `F = evB` includes `B`; MathJax config placed before loader; DPR chart.
- `Motor_Effect_3D.html`: All translations describe amber `B` and green `I` arrows; rod motion constrained inside magnet gap with accurate force-arrow sign; Chart.js labels translated; `setPixelRatio` + `dt`.
- `Nuclear_Fission_Chain_Reaction.html`: Shared geometries/disposed materials (no per-frame trail leak); control-rod hitbox matches visual `rodTop`; density change clears stale `kEst`/`overheat`; burst timers cancelled on Reset; DPR chart redrawn on update only.
- `Radioactive_Decay_Half_Life.html`: Shared/disposed particles & sparks; mid-run `N₀`/`T½` edit keeps theory continuous; `dt` motion; DPR chart redrawn only on state/resize/lang change.
- `Rayleigh_Criterion_3D.html`: Hankel asymptotic expansion for `besselJ1(x)` when `|x| > 10` (no explosion at `x > 25`); isotropic Airy disk aspect ratio; x-axis matches `±2 θ_min`; aperture scales with `d`; dynamic `sepSlider` range; no raw `$...$` in `#extra-readout`; `德布羅意` in `zh-hk`.
- `RC_Circuit.html`: Correct clockwise/counter-clockwise current arrow on bottom wire; proper two-way switch disconnecting battery on discharge; gaps for all components; horizontal plates with visible `fillFrac` fill; proportional mobile layout.
- `Ripple_Tank.html`: Multi-source Huygens single-slit diffraction depends visibly on slit width `a`; oblique refraction bends wavefronts obeying Snell's law with meeting ray arrows; optical path length integral for shallow box; fixed `deepSpeed`; enforce `slitWidth <= slitSep - 0.15`; wide initial `Single-slit` preset; safe `ArrowHelper` material-only disposal.

---

### Wave 4 — Tier 4 Polish (`fix/wave-4-tier4-polish`)
**Files (2):**
1. `DC_Circuit_Internal_Resistance.html` — Flip `vLoad` to face `+X` (or use `THREE.Sprite`), clamped `dt` + cap particle speed `< 0.4 / count` to eliminate wagon-wheel aliasing at `I > 2.5 A`, localize `'EMF E'`, move `PhysicsI18n.aliasKeys(translations)` to top-level initialization.
2. `Wind_Turbine_Power_3D.html` — Guard `typeof THREE !== 'undefined'`, mobile legend/hint spacing + graph `h3` above canvas + 44px sliders, add `zh-cn` button/bundle (fix `'zh-CN'` typo), `1 - Math.exp(-3 * dt)` rotor smoothing & hide wind arrow when `v === 0`.

---

## 5. Verification Protocol (Run for Every Wave PR)

### Step A — Serve Locally
```bash
python3 -m http.server 8080 --directory .
```

### Step B — Automated Static Check (Pass Wave Filenames as Args)
```bash
python3 - <<'EOF' AC_Generator.html
import re, sys

for f in sys.argv[1:]:
    if not f.endswith('.html'):
        continue
    src = open(f, encoding='utf-8').read()
    errs = []
    is_three = bool(re.search(r'THREE\.|three(\.min)?\.js', src))
    if is_three and 'setPixelRatio' not in src:
        errs.append('missing setPixelRatio')
    if ('<canvas' in src or is_three) and 'devicePixelRatio' not in src and 'setPixelRatio' not in src:
        errs.append('missing DPR scaling')
    if not re.search(r"addEventListener\s*\(\s*['\"]resize['\"]|ResizeObserver|onresize", src):
        errs.append('missing resize handler')
    if re.search(r'\bsim-shell\s*(?=[>/\s])', re.sub(r'class\s*=\s*["\'][^"\']*["\']', '', src)):
        errs.append('bare sim-shell attribute (must be inside class="")')
    if re.search(r'<canvas[^>]*data-gl-host', src):
        errs.append('data-gl-host placed directly on <canvas>')
    if not ("'zh-cn'" in src or '"zh-cn"' in src):
        errs.append('missing zh-cn bundle/button')
    if 'PhysicsI18n.set(' in src and 'persist' not in src:
        # manual check: ensure boot path does not overwrite localStorage
        pass
    print(f"{f}: {'PASS' if not errs else 'FAIL -> ' + ', '.join(errs)}")
EOF
```

### Step C — Browser E2E Checklist (Desktop `1366×800` + Mobile `390×844` DPR 2)
For **every** HTML file modified in the wave:
1. Open in Chrome via `http://localhost:8080/<file>` (never `file://`).
2. Test all 3 languages by setting `localStorage.setItem('preferred_language', lang)` and **reloading** for `en`, `zh-hk`, and `zh-cn`:
   - 0 console errors, 0 uncaught `pageerror`s, 0 broken network requests.
   - All UI, `<option>`, formula notes, chart labels, and canvas/3D labels render in the active language; `<html lang>` matches (`en` / `zh-HK` / `zh-CN`).
   - Switching to `zh-cn` / `zh-hk` and back to `en` while paused preserves Pause/Resume text and does not crash.
3. Check mobile `390×844` (DPR 2):
   - `document.documentElement.scrollWidth <= document.documentElement.clientWidth` (0px horizontal overflow).
   - Canvas backing resolution matches CSS size × `min(dpr, 2)` (sharp text and graphics, zero zero-size canvases).
   - Bottom-left legend badges do not overlap bottom-right camera hints; sliders are draggable; practice questions are reachable by scrolling.
4. Exercise controls & slider extremes (`min`, `max`, edge cases listed in the wave's spot-check), Pause → Wait → Resume, and Reset.
5. Check live motion across 2+ seconds (no teleporting, no runaway acceleration, no frozen loops, no leaked duplicate `rAF` loops).
6. For Three.js files with dynamic spawns/slider rebuilds, drag sliders rapidly 20× or run 30 seconds and verify `renderer.info.memory.geometries` and `renderer.info.memory.textures` stay bounded (do not climb monotonically).

---

## 6. Ready-to-Paste Cursor Prompts

### Template (Replace `<WAVE_ID>`, `<BRANCH>`, and `<FILE_LIST>`)
```text
You are taking over Option C remediation for paulng99/physics_animations.
First sync with origin/main and create a new branch `<BRANCH>` off latest `main`.

Read these repo files carefully before editing:
1. AGENTS.md, DESIGN_SYSTEM.md, .cursorrules, shared/i18n.js
2. docs/CURSOR_HANDOFF.md (especially Sections 2, 3, 4 `<WAVE_ID>`, and 5)
3. The exact per-file sections in docs/AUDIT_REPORT.md for every file in scope below

Scope (EDIT ONLY these files — do not touch any other simulation):
<FILE_LIST>

Requirements:
- Fix EVERY [HIGH], [MED], and [LOW] item listed in docs/AUDIT_REPORT.md for each file in scope.
- Satisfy all 6 Non-Negotiable Engineering Requirements in docs/CURSOR_HANDOFF.md Section 2 (HKDSE physics accuracy, clamped dt, Three.js disposal safe for r128 ArrowHelper, HiDPI/resize/mobile 390x844 UX, full en/zh-hk/zh-cn i18n without overwriting localStorage on boot, shell & CDN guards).
- Keep each simulation a standalone single-file HTML (no bundler/build step).
- Preserve practice_questions hooks and unrelated comments.

Verification before PR:
- Run the static check script in docs/CURSOR_HANDOFF.md Section 5B against all modified .html files.
- Serve with `python3 -m http.server 8080 --directory .` and test every modified file in browser across en / zh-hk / zh-cn (setting localStorage before reload), desktop 1366x800 + mobile 390x844 DPR 2, slider extremes, Pause/Reset, renderer.info.memory stability, and every `<WAVE_ID>` physics spot-check.
- Open a GitHub PR targeting `main` titled "fix(<WAVE_ID>): ..." with a checklist confirming each audit item fixed and verification evidence (0 console errors, 0 overflow, memory check).
```

### Quick-Start Prompt for Wave 1 (Copy & Paste Directly into Cursor)
```text
You are taking over Option C remediation for paulng99/physics_animations.
First pull latest `origin/main` and create branch `fix/wave-1-crashes-tier1` off `main`.

Read AGENTS.md, DESIGN_SYSTEM.md, .cursorrules, shared/i18n.js, docs/CURSOR_HANDOFF.md (Sections 2, 3, Wave 1, and 5), and the corresponding file sections in docs/AUDIT_REPORT.md.

Scope (ONLY these 9 files):
- shared/gl-overlay.js
- Magnetic_Field_Visualizer.html
- Convex_Lens_3D.html
- Current_Balance_3D.html
- Lorentz_Force_3D.html
- Photoelectric_Effect.html
- Work_Energy_Power_Analyzer.html
- Momentum_Collision_Lab.html
- Projectile_Motion_Graphs.html

Fix every [HIGH], [MED], and [LOW] issue listed in docs/AUDIT_REPORT.md for these files, following all 6 Non-Negotiable Engineering Requirements and Golden Patterns in docs/CURSOR_HANDOFF.md. Keep each simulation a standalone single-file HTML with no build step.

Verify via static checks + local HTTP server (`python3 -m http.server 8080 --directory .`) across en / zh-hk / zh-cn (localStorage reload test), 1366x800 + 390x844 DPR 2, slider extremes, Pause/Reset, renderer.info.memory stability, and all Wave 1 physics spot-checks. Commit and open a PR targeting `main` with a full checklist.
```

---

## 7. Post-Merge Final QA Gate (After All 8 PRs Merge to `main`)

Once Waves 1, 2A, 2B, 2C, 2D, 3A, 3B, and 4 are merged:
1. Run the **Section 5B static check across all 50 `.html` files** — require **50 / 50 PASS**.
2. Run a full headless Chrome smoke test (desktop `1366×800` + mobile `390×844` DPR 2) across **all 50 sims** for each of `en`, `zh-hk`, and `zh-cn`:
   - `0` console errors and `0` page errors across all 300 loads (50 × 2 viewports × 3 languages).
   - `0` failed requests.
   - `0` horizontal overflow (`overflowX <= 0`) on `390×844`.
   - `0` low-DPI canvases (`px >= css * min(dpr, 2) - 2`).
   - `0` zero-sized canvases.
3. Spot-check `shared/gl-overlay.js` back links on `Refraction_Critical_Angle_TIR.html` (`index.html#optics`) and `Stellar_Evolution_HR_Diagram.html` (`index.html#astronomy`).
4. Update the wave status table in Section 4 (or archive the audit) and re-check the deployed GitHub Pages / Vercel URL.
