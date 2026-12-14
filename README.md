# Anatomy of a Particle Field: A Line-by-Line Walkthrough

*How a single HTML file turns about 2,800 glowing dots into a terminal-styled, mouse-reactive 3D animation.*

This page is an interactive particle animation. The dots fly into different 3D shapes (a spiral vortex, a double helix, a trefoil knot, or any word you type), react to your mouse, and sit under a fake Linux terminal overlay. This guide goes through the file in the order it appears.

---

## 1. HTML head

| Code | What it does |
|---|---|
| `<html lang="en">` | Declares the page language. |
| `<meta charset="utf-8">` | Lets the page use any character. |
| `<meta name="viewport" ... viewport-fit=cover>` | Fits phone screens and draws edge to edge. |
| `<title>` | The browser tab text. |
| `<link ... JetBrains+Mono>` | Loads the monospace font from Google Fonts (weights 400 and 700). |

---

## 2. CSS

- **`:root{...}`**: defines color variables (background, text, dim, accent, violet, hot pink) so JavaScript can recolor everything later.
  - `color-scheme:dark` makes scrollbars and form controls dark.
  - `padding-top/bottom: env(safe-area-inset-...)` keeps content clear of phone notches and system bars.
- **`html{scroll-padding-top...}`**: the same safe-area idea, for scrolling.
- **`html,body{...}`**: full height, no margin, dark background, no scrolling, monospace font at 13px.
- **`canvas{...}`**: stretches over the whole screen. `touch-action:none` stops touch dragging from scrolling the page, and the cursor becomes a crosshair.
- **`.hud`**: the text overlay. `pointer-events:none` lets clicks pass through to the canvas, and `text-shadow` adds a faint glow.
- **`.top` and `.bot`**: pin one block to the top and one to the bottom, offset by the safe areas. `.bot` is a wrapping flex row.
- **`.p`, `.ok`, `.ok b`**: color the prompt text, dim status text, and bold highlights.
- **`.cmds`**: a wrapping row for buttons. `pointer-events:auto` turns clicking back on for them.
- **`button{...}`**: strips default styling so buttons look like terminal text. Hover or `aria-pressed=true` makes them accent-colored and underlined. `:focus-visible` gives keyboard users a violet outline.
- **`input{...}`**: the same treatment for the text box, with just a bottom line.
- **`@media(pointer:coarse){input{font-size:16px}}`**: on touch devices, stops iOS from zooming in when you tap the input.
- **`.stat`**: right-aligns the stats block.
- **`.cur` and `@keyframes bl`**: draw a blinking block cursor. `steps(1)` makes it blink on and off instead of fading.
- **`@media(prefers-reduced-motion...)`**: turns off the blinking for users who want less motion.

---

## 3. HTML body

- **`<canvas id="c">`**: where all particles are drawn. The `aria-label` describes it for screen readers.
- **`.hud.top`**: three fake terminal lines: a command prompt, an "OK" status line, and the current mode name (`id="mode"`).
- **`.hud.bot` (left)**: the mode buttons (`--assemble`, `--quantum-vortex`, `--cyber-decrypt`, `--torus-knot`), a palette button, the text input (default "ARUNA"), and a hint line.
- **`.hud.bot` (right)**: node count, active count, uptime clock, a fake kernel version, and a prompt with the blinking cursor.

---

## 4. JavaScript setup

- **`(()=>{ ... })()`**: wraps everything so its variables don't leak into the global scope.
- **`const cv=..., g=cv.getContext('2d')`**: gets the canvas and its 2D drawing context.
- **`mobile`, `rm`**: detect a small screen and the reduced-motion preference.
- **`N=mobile?1500:2800`**: fewer particles on phones.
- **`F=800`**: the "focal length" for 3D perspective.
- **`TAU`**: 2π.
- **`HEX`**: the hex digits used in decrypt mode.
- **`let W,H,D,cx,cy,R,mode=1,modeT=0,auto=true,T=[]`**: width, height, pixel ratio, center point, shape radius, current mode (starts on vortex), time of the last mode change, whether auto-cycling is on, and the list of target shapes.
- **`px,py,mx,my,waves`**: raw pointer position, smoothed pointer offset, and active click shockwaves.

---

## 5. Palettes

- **`PALS`**: three color themes (teal, amber, neon).
  - `a` and `b` are the start and end hues of the particle gradient.
  - `hot` is the flash color for fast particles.
  - `mesh` and `wave` are RGB values for the cursor lines and shockwave ring.
  - The rest feed the CSS variables.
- **`setPal(k)`**: switches themes. It builds 30 `hsl` shades along the gradient, then appends the hot color (index 30) and white (index 31). It also updates the CSS variables so the text recolors, and changes the palette button label.
- **`setPal(0)`**: applies teal at startup.

---

## 6. Particles

`const P=[]; for(...)` creates N particles. Each starts at a random spot in a 60-unit cube and has:

- a velocity (`vx, vy, vz`)
- a spring stiffness `k`, so they move at different speeds
- a hue offset `h`
- a size `s`
- a random value `d`, used for timing and scatter

---

## 7. `build()`: computing the four target shapes

Each particle gets one target point in each shape.

### Vortex (`v`)
Three spiral arms (`i%3`). Each point gets a random radius, biased toward the center by `pow(...,.65)`. Its angle grows with radius to make the spiral, plus a small jitter. A thin vertical spread is thicker near the core.

### Helix (`h`)
Points are spread along a vertical axis, with the angle depending on height. `(i%2)*Math.PI` offsets every other point by half a turn, which makes two strands. Every 6th point becomes a "rung" at a random spot between the strands.

### Torus knot (`k`)
A trefoil knot curve, with `u` going once around the loop. Each point gets random jitter to give the tube some thickness.

### Text (`t`)
1. A hidden canvas draws your word in white.
2. If the word is too wide, the font is shrunk to fit.
3. It scans every 2nd pixel and collects the coordinates of the filled ones.
4. It shuffles them and scales them to fit the screen (width capped at 1000px, height at 40% of the screen).
5. Particles are assigned to those points in turn, with a little z-depth scatter.

### Storage
`T=[t,v,h,k]` stores the shapes in mode order: **0** text, **1** vortex, **2** helix, **3** knot.

---

## 8. Sizing

- **`size()`**: reads the device pixel ratio (capped at 2 for performance), sets the canvas to full window size, scales the drawing context, calculates the center and radius `R`, then calls `build()` again.
- **`addEventListener('resize', size); size();`**: re-fits on resize and runs once at startup.
- **`document.fonts.ready.then(build)`**: rebuilds the text shape once the web font has loaded, so the letters are measured with the right font.

---

## 9. Controls

- **`setMode(m, manual)`**: switches shape, records the time (for the decrypt effect), and turns off auto-cycling if you picked it yourself. It also updates the pressed button and the mode label.
- **Mode button hookup**: the `querySelectorAll('button[data-m]')` line wires up the mode buttons.
- **`keydown` listener**: keys 1 to 4 pick a mode and P cycles the palette. It is ignored while typing in the text box.
- **`#pal` click**: cycles the palette.
- **`txtEl 'input'` listener**: on every keystroke it saves the word (falling back to "ARUNA" if empty), rebuilds, and switches to assemble mode. Pressing Enter blurs the input.
- **`setInterval(... 9000)`**: every 9 seconds, moves to the next mode if auto-cycling is still on.
- **Pointer listeners**: `pointermove` tracks the mouse or finger, `pointerleave` clears it, and `pointerdown` also adds a shockwave at that point.

---

## 10. The animation loop (`frame`)

Runs about 60 times a second.

1. **Fade and glow.** Paints a mostly transparent dark rectangle over the screen, so old frames fade and leave trails. Then it switches to `lighter` blending, so overlapping dots add up and glow.
2. **Smooth the mouse.** `mx, my` ease toward the pointer position, so the rotation feels gentle.
3. **Rotation targets.** `tY` is the Y rotation. In assemble mode it gently sways; otherwise it spins slowly (unless reduced motion is on) and follows the mouse. `tX` is the tilt. The vortex is tipped to about 1.0 radian so you view the spiral from above. `yaw` and `pitch` ease toward those targets.
4. **Per particle:**
   - Takes the target point for the current mode and rotates it around Y, then X, using precomputed sines and cosines.
   - Applies a spring force: `velocity += (target − position) × stiffness`.
   - Projects 3D to 2D: `sc = F/(F+z)` shrinks distant points toward the center.
   - **Mouse repulsion:** within 140px (`19600 = 140²`) it pushes the particle away, harder when closer. Points within 110px are saved in `near` (up to 64) for the mesh lines.
   - **Shockwaves:** each ring expands at 0.6px per ms. Particles within 50px of the ring's edge get shoved outward and randomly in z, fading as the wave ages.
   - Applies friction (×0.9), moves the particle, and re-projects it.
   - Measures speed. Fast particles count as "active" and get the hot colors (index 30 or 31). Otherwise the color comes from a mix of its random hue and its depth.
   - Alpha depends on depth, so farther particles are dimmer.
   - **Drawing:** in decrypt mode, for the first 3.2 seconds after switching, every other particle draws a flickering hex character instead of a dot, each settling at its own random time. Everything else draws a small square.
5. **Cursor mesh.** Connects pairs of nearby particles (under 60px apart) with faint lines that fade with distance.
6. **Shockwave rings.** Draws each ring as a fading circle.
7. **HUD update.** Every 250ms it updates the active count and the uptime clock.
8. **`requestAnimationFrame(frame)`** schedules the next frame.

The last two lines paint the canvas dark once and start the loop.

---

## Notes

- The "cyber-decrypt" mode shows the helix, and the hex-character effect only lasts about three seconds.
- The file has no `<!DOCTYPE html>` at the top. Browsers cope, but it's worth adding as the first line.
