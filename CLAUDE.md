# Bjorn Tanamal — 3D portfolio

Frontend-developer portfolio for Bjorn Tanamal. A moody, real-time three.js room: a desk lit by a warm architect lamp, with a Lenovo LOQ laptop. The laptop's screen is a live Windows 11-style desktop that holds the actual portfolio content. The interaction model is closely modeled on Henry Heffernan's portfolio (henryheffernan.com), but the objects and look are original: modern, dark, cozy, rainy night.

This is a static site: no build step, no framework, no backend. `index.html` holds all the CSS and JS. three.js is vendored in `lib/`.

## Run locally

Any static server works, because the page uses ES modules and fetches files:

```
npx serve .        # or: python -m http.server 8000
```

Opening `index.html` straight from disk (`file://`) will NOT work.

## File map

| Path | What it is |
|---|---|
| `index.html` | The whole site: styles, markup, all JS (module script) |
| `scene.glb` | Exported Blender scene: meshes + UVs only, no materials or lights |
| `tex/<group>.jpg` | Baked lighting textures, night (lamp on) |
| `tex/day/<group>.jpg` | Baked textures for light mode (lamp off, daylight) |
| `img/` | Project screenshots, thumbnails, profile photo, OG image |
| `Bjorn_Tanamal_CV.pdf` | CV download |
| `favicon.ico`, `icons/favicon-*.png` | Bjorn's BT logo: favicons, and the loading-screen logo (`icons/favicon-512x512.png`). Keep this logo; do not replace it. |
| `lib/three.module.js` + `lib/addons/...` | three.js r160: GLTFLoader, CSS3DRenderer, BufferGeometryUtils |

Groups (mesh name prefix → texture): `Floor, Desk, Laptop, Lamp, Mug, Notebook, Plant, Chair, Mouse, Charger, Cord`, declared in `const GROUPS=[...]`. Every mesh whose name starts with a group name gets `MeshBasicMaterial` with that group's baked map. There is no real-time lighting.

Special nodes in the GLB:
- `Screen`: the laptop screen plane. It is drawn as a transparent black "hole" (`NoBlending`, opacity 0) so the CSS3D layer behind the canvas shows through. That's how the live HTML desktop appears on the 3D laptop.
- `MugTop`: an empty where the coffee steam spawns.
- `BulbPoint`: an empty at the lamp bulb.

## How the page works (in order)

1. **Loading screen, then straight into the room.**
   - `#start` (class `loading`) shows the BT logo, five-dot spinner and progress bar fed by `LoadingManager`.
   - When loading finishes, `mgr.onLoad` calls `enterScene()`, which fades `#start` out and shows "Click anywhere to begin".
   - This is the only intro screen. Bjorn asked for no lock screen, no sign-in screen and no Welcome spinner; don't add them back.
   - `startAudio()` runs on the first click in the room (`pointerdown`), because browsers only allow audio after a user gesture.
2. **Camera state machine** (`state`):
   - `far`: slow orbit with mouse parallax. Click anywhere → `desk`.
   - `desk`: front view of the desk with strong mouse follow. Hovering the screen mesh → `screen`. Clicking empty space → `far`.
   - `screen`: the camera flies into the laptop screen. Leaving goes back to `desk`: the cursor more than 16 px past the left, right or top edge for 250 ms, the cursor leaving the browser window (except through the bottom edge), a click outside the screen (clicks up to 60 px below it still count as on-screen), or Esc (steps back one level).
   - Moving the cursor below the screen never leaves: Bjorn asked that overshooting the taskbar must not throw visitors out.
   - Leaving the laptop keeps its windows open as they were (only the Start menu closes).
   - While the visitor is on another tab or window (`away`, set on `blur`, `visibilitychange` and on clicking a `target=_blank` link) and for 1.2 s after they return, leaving the screen is ignored, so they come back to the laptop exactly as they left it.
   - Clicking a new-tab link inside the laptop also saves a snapshot of the windows (`root._snap()`: open, maximized, z-order, open project, scroll) to `sessionStorage['bt-return']`. If the browser reloads the tab, `enterScene()` restores it with `restoreReturn()` and goes straight into the screen. The snapshot is cleared when the visitor returns without a reload.
   - Touch: `touch` (from `(pointer: coarse)`, then updated from each `pointerdown`'s `pointerType`) adds `body.touch`. On touch the prompts say "Tap anywhere to begin", then "Tap the laptop to open it" in the desk view (there is no hover), desktop icons open with one tap, and a "← Back" button shows while inside the laptop.
   - Flat mode: when the camera arrives at the screen and `wantFlat()` is true, a flat full-screen copy of the desktop (`#flat`) shows with "← Back". `wantFlat()` is true whenever the 1440 px desktop would be drawn narrower than ~860 px (phones, portrait tablets, small windows) or on touch screens under 500 px tall (phones in landscape). Windows in `#flat` start below the Back button. Resizing or rotating keeps flat mode on without flashing it off, so window scroll positions survive.
   - While flat mode covers the screen, the WebGL and CSS3D layers are hidden and the render loop skips drawing, to save battery on phones.
3. **Laptop desktop** (`buildUI(root)`): built twice, once into `#ui` (the CSS3D object, 1440×810, 16:9) and once into `#flat` (phones).
   - Desktop icons: double-click on desktop, tap on phone.
   - Taskbar with running indicators, Start menu, and windows with minimize, maximize and close.
   - The tray shows wifi, volume and a charging battery (the 3D laptop is plugged into its charger).
4. **HUD** (top-left, typed in on first desk arrival): name, title and live clock, plus:
   - `#snd`: mute.
   - `#lite`: light mode.
5. **Light mode:**
   - `dayMat()` patches `MeshBasicMaterial` via `onBeforeCompile` to crossfade night and day maps with uniforms `U.mix` and `U.dim`.
   - `setDay()` and `stepLight()` run the lamp-off / lamp-on animation.
   - It also lerps the clear color and fog (night `#030305`, day `#b5b0ab`) and plays the synthesized lamp-switch click.
   - Day textures lazy-load about 1.2 s after the night scene is ready (6 s on touch devices; not at all on data-saver or 2g/3g connections, where they load when light mode is first turned on).
6. **Coffee steam:** a Henry / three.js-journey style shader. It's a twisted plane using a procedurally generated tileable perlin texture (`perlinTex()`), billboarded around the vertical axis. It's white in both modes.
7. **Audio** (all synthesized with Web Audio, no files):
   - `rain()`: steady hiss, low roof rumble and random panned droplets.
   - `click()`: UI clicks.
   - `lampSwitch()`.

## Editing content (most common task)

All content is in `index.html`, near `/* ---------- desktop content`. It was carried over from the previous React portfolio's `src/data/portfolio.js`.
- `ME`: name, email, location, CV path, and social links (GitHub, LinkedIn, Instagram).
  - Every email link (`mailto:`) also copies the address and shows a short "Email copied" notice (`#toast`), because `mailto:` silently does nothing on computers with no mail app set up.
- `works`: 9 projects. Each has `id`, title `t`, subtitle `sub`, `tag`, `status`, `thumb` (card image), optional `live` URL, `stack`, and a `cs` object.
  - Every project opens as a case study inside the Works window, drawn by one shared renderer, `csView` (the design Bjorn approved in Dec 2026, modeled on the Quotely case study). Top to bottom: "‹ All projects", eyebrow `CASE STUDY · type · year`, big uppercase title, intro plus "Visit live site ↗" (only with `live`; never a "View code" button), hero screenshot, detail cards (`meta`), The problem / The idea cards, a "What I did" row with stack chips ("Built with" when there's no `did`), KEY FEATURES as zig-zag rows (text and a `FIG. N` captioned screenshot, alternating sides; full width when a feature has no image), a dashed "What I left out, and what's next" card with up to 3 `NEXT` tiles, and "Explore {name}." with the live link. Bjorn removed the "Next project" / "Email me" cards at the end; don't add them back.
  - `cs` shape: `{type, year?, intro, hero:{src, alt, tall?}?, meta:[[label, value, liveDot?]], problem?, idea?, did?, features:[{title?, text, img:{src, alt, cap, narrow?}?}], next:{text, items:[...]}?}`. Anything missing is skipped. `tall` makes a full-page screenshot scroll inside a capped frame; `narrow` centers a portrait image at about 340 px.
  - Only Quotely has the full content so far. The others carry their old description, features, stack and screenshots, and their problem / idea / what I did / what's next sections stay hidden until Bjorn writes them. A card gets the light-blue "Case study" badge once its project has `problem` filled in.
  - New case-study images go in `img/case/<project-id>/`. Older screenshots stay in `img/projects/`.
  - Layout switches to one column with a container query on `.cs` (760 px), so it works the same in a normal, maximized or phone (`#flat`) window.
- `experience` and `skills`: work history and grouped skills shown in About me. Both match the CV; keep them in sync when the CV changes.
  - About me is a two-column layout: Bjorn's full-length photo (`img/profile-full.webp`) in a sticky left column with name, role and an "Open to full-time remote work" badge; on the right, intro, a three-number stats row, skills, experience, education and buttons. On phones it stacks, photo first.
- `apps`: the four desktop items: Works, About me, Contact, and `Bjorn_Tanamal_CV.txt`, a Notepad-style window showing the CV as text (`CV_TXT`) with a "Download CV (PDF)" button.
  - If the PDF CV changes, update `CV_TXT` to match. Its `=====` divider lines are drawn clipped to the window width.

Assets:
- `img/projects/<key>.webp`: full screenshots, max 1200px wide.
- `img/case/<project-id>/`: case-study hero and feature images (Quotely's are up to 1600px wide).
- `img/thumbs/<key>.webp`: 720×450 card thumbnails.
- `img/profile.jpg`: round photo used in the Start menu.
- `img/profile-full.webp`: full-length photo in About me (760 px wide).
- `img/wallpaper.webp`: the laptop desktop wallpaper (Bjorn's navy wave art, 768×1536 portrait). On the wide laptop screen it is `cover`ed at `0 14%`, a horizontal slice with the navy waves on the left (behind the icons) and white on the right. So the desktop greeting (`.hello`) uses navy text there, while on phones (`#flat`) the whole image shows and the greeting, at the bottom-left on navy, stays white.
- `img/og.jpg`: social preview image.
- `favicon.ico` and `icons/`: the BT logo (also shown on the loading screen).
- `Bjorn_Tanamal_CV.pdf`: the CV download.

Positioning: frontend developer and web designer. Don't add AI video, CapCut or video-editing content. The old site's testimonials were intentionally not carried over.

## MIGRATION: replacing the old React portfolio (do this first)

Repo: `github.com/Beeejooorn/My-Portfolio`. Local copy: `C:\Users\Bjorn\.vscode\My_Portfolio(Official)`.
- `master` is the live React + Vite + Tailwind site.
- The local folder is currently checked out on a Codex branch: `codex/redesign-m3-smooth-reveal`. Branches `codex/redesign-m0` through `m9` exist from an earlier, unfinished React redesign. They are superseded by this site; leave them alone and don't merge them.

Steps (ask Bjorn before anything destructive or before pushing):
1. `git status`. Commit or stash anything uncommitted. Then `git checkout master` and `git pull`.
2. Back up the old site: `git tag react-portfolio-final` and `git push origin react-portfolio-final`.
3. Create branch `3d-portfolio`. Remove everything tracked except `.git` (`git rm -r .`). Then copy in every file from this folder, keeping the structure.
4. Run it locally with `npx serve .` and check:
   - loading screen → room;
   - hover into the laptop;
   - Works, a project page, About me, Contact;
   - light mode, sound;
   - phone size (flat mode).
5. Commit. After Bjorn says OK, merge into `master` and push.
6. Hosting: find out where `master` deploys (Vercel, Netlify or GitHub Pages) and switch it to a static site: no build command, output = repo root. On Vercel that means Framework Preset "Other", with build and install commands empty.
7. Once the final URL is known, change `og:image` in `<head>` to an absolute URL (`https://<domain>/img/og.jpg`).

## Still to do

- [x] Migration above (live on Vercel at https://bjorntanamal.vercel.app; old site tagged `react-portfolio-final`)
- [x] Absolute `og:image` URL (`https://bjorntanamal.vercel.app/img/og.jpg`)
- [ ] Optional: self-host the Google Fonts

## Deploying

It's static, so it works on GitHub Pages, Netlify, Vercel or Cloudflare Pages with no build step. Publish the repo root.
- Keep the folder structure: `index.html` loads `scene.glb`, `tex/...` and `lib/...` by relative path.
- On Vercel or Netlify, set "framework: none / other" and leave the build command empty.
- `vercel.json` also sets caching: `lib/` (vendored three.js, never changes) is cached for a year; `tex/`, `img/`, `icons/` and `scene.glb` for an hour, then served from cache while revalidating for up to a week. If you replace an image with a new one under the same name, returning visitors may see the old one once before it refreshes.
- Total size is about 9 MB, mostly textures. The night set loads first and the day set lazy-loads.

## Re-baking the 3D scene (only if the room itself changes)

The 3D scene is authored in Blender 5.x on Bjorn's laptop:
`C:\Users\Bjorn\Documents\PortfolioRender\live\live_scene.blend`
- Each group is one joined mesh with its own UV map. Each of its materials has an Image Texture node named `BAKE` pointing to image `bake_<Group>`.
- Bake settings: Cycles **COMBINED**, 768 samples, margin 16, no denoise. Save with `image.save_render(path)` so AgX view transform is applied. Night outputs go to `bake/<group>.jpg`, day outputs to `bake_day/<group>.jpg`.
- Night vs day: lights `LampSpot`, `LampFill`, `ChairRim` and `Moon` are on for night. `DaySky` and `DayWin` are on for day. Day also sets `BulbM` emission to 0, `FloorM` to greige, and a brighter world background.
- Post-process every texture: OpenCV `fastNlMeansDenoisingColored(im,None,3,3,7,21)`. The floor also gets a radial fade into the background color: night r .16→.45 to BGR (5,3,3), day r .07→.24 to BGR (171,176,181).
- Export the GLB with: `export_format='GLB', use_selection=True, export_yup=False, export_materials='NONE', export_normals=False, export_apply=True`. Select all groups plus `Screen`, `MugTop` and `BulbPoint`. **Z is up** in this scene.
- The screen is 16:9 and the CSS desktop is 1440×810. If the `Screen` plane size changes, keep that ratio.

## Style rules

- Moody, dark, modern. The warm tungsten lamp is the main light. Light mode is a calm warm greige, not pure white.
- Windows 11 visual language on the laptop desktop.
- Color scheme (Bjorn's choice): navy/blue palette `#0A1931` (deepest navy), `#1A3D63` (navy), `#4A7FA7` (steel blue), `#B3CFE5` (light blue, the accent: labels, numbers, primary buttons with `#0A1931` text) and `#F6FAFD` (headings). Also in `:root` as `--navy --navy2 --steel --sky --mist`. Greys are cool, tinted toward blue. It applies to the laptop desktop, windows, HUD and prompts. The 3D room keeps its baked warm lamp light, the BT loader stays black and white, and the Windows app icons keep their own colors.
- Interaction should stay faithful to Henry Heffernan's portfolio: hover-to-enter screen, click-out to leave, no extra on-screen buttons on desktop.
- Respect `prefers-reduced-motion` (already wired through `reduce`).
