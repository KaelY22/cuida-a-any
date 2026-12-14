# CUIDA A ANY (v1)

Virtual pet de Any en Phaser 3 (TypeScript strict + Vite). Repo público `cuida-a-any` → https://cuida-a-any.pages.dev

> Estado: **v28 desplegado** (migración completa a TS strict, `tsc --noEmit` 0 errores).
> Existe una **v2** reescrita desde cero cuyo código se perdió (nunca tuvo remote). Su diseño completo vive en `~/Proyectos/config/docs/cuida-any-v2.md`. Antes de construir, leer ese doc.

## STACK Y SETUP

- **Vite 8.2.1 + Phaser 3.60 + TypeScript strict**. Assets en `public/assets/` (verbatim, paths de Phaser intactos).
- `sw.js` con placeholder `__PRECACHE_LIST__` que `scripts/gen-sw.mjs` reemplaza en build (precache = todos los archivos de `dist`).
- `_redirects` y `sw.js` en `public/`. Type-check: `npx tsc --noEmit`.
- Scripts: `dev`/`build`/`deploy` (vía `node node_modules/vite/bin/vite.js`). ⚠️ `deploy.sh` **no** corre build → rebuild antes o usar `npm run deploy`.
- Tests: kitchen/decay/menu/features (`.mjs`) con `npm test` (build + todos).

## ARQUITECTURA

- **Mundo fijo 2560×1440 + cámara cover**: `Scale.RESIZE` (canvas = viewport); cada escena llama `fitCamera()` → `zoom = max(vw/2560, vh/1440)` centrado en (1280,720). Posiciones en coords de MUNDO (constante `LAYOUT` por escena). Banda segura interactiva central ~700 px (x∈[930,1630]) para cualquier aspect ratio.
- **Escenas**: RoomScene (dormir), KitchenScene (comer), SalonScene (vestidor), LoadScene. Switch con stop+start. `?renderer=canvas` fuerza CANVAS.
- **Precarga total en LoadScene** (decisión de Kael: "todo debe ser instantáneo"): bgs + 112 comidas + ui + audio upfront con progreso real en el splash DOM. No liberar texturas ni lazy-load por escena.
- **GameState**: localStorage `any_game_data`; `safeGet`/`safeSet` con fallback en memoria; `forceSave` en beforeunload+pagehide+visibilitychange(hidden); `throttledSave` con fallback `setTimeout` (requestIdleCallback no existe en iOS). Decaimiento offline: hambre/sed −1/min, sueño −4/min, salud −0.25/min (durmiendo +4/+1).
- **UIManager**: top bar (ajustes + hamburguesa + 4 píldoras `.status-pill`, `.low` <25 pulsa rojo); ajustes desde array `settingsActions`; modal de estado desde `statsList` (refresh 500 ms); menú de habitaciones desde array `ROOMS` (**agregar escena = agregar 1 objeto**).
- **FOOD_DATABASE**: 112 comidas, 15 categorías. Balance v11: agua t[15,20]+healthChance .35/2; frutas/verduras h[8,14]; helados hidratan t[6,10]; hamburguesa/pizza/enmoladas/pozole health [−2,−1].
- **Comida**: solo drag & drop; hitbox boca `mouthBox` (35% ancho × 28% alto, centro y−0.02·displayHeight — verificada por Kael); la boca se abre al acercar; drop fuera → regresa al plato. `canEatFood` rechaza si el stat que sube ≥99.5 (no 100: el decaimiento deja 99.98); dual solo si ambas están llenas.
- **Logros**: 12, `bumpCounter` → `checkAchievements` → cola de toasts (1 a la vez, 3.8 s, `toastDrop`) + `achievement-unlock.mp3`; modal con progreso x/y.
- **Tutorial bloqueante**: `#tutorial-blocker` z-195 con `clip-path evenodd` (agujero real sobre lo permitido); overlay z-200 siempre encima; `.lifted` esquiva menús; solo el paso 'feed' permite drag (`window.tutorialDragOK()`); **el paso final requiere `last: true`** o nunca cierra.
- **Dock**: círculos flotantes independientes con entrada stagger `circleIn`; activo = color de la sala + pop.
- **Vestidor**: `OUTFITS` en SalonScene (**agregar ropa = objeto + sprite**); modal con previews CSS del spritesheet (1800×1350, 4×3 frames de 450, `background-size:400% 300%`); aplica `GameState.outfit` + `applyOutfit()`.
- **Boot guard**: pre-boot con pending+confirm 600 ms solo para críticos, lista `__failedResources`, watchdog 10 s; post-boot cualquier error muestra overlay (Phaser 3.60 no captura errores de escena). Fallback CDN jsdelivr→unpkg.
- **webglcontextlost**: `preventDefault` + visibilitychange → `isContextLost()` → `location.reload()` (fix del canvas negro al volver de segundo plano).
- **PWA/sw**: precache con dedupe `Set` + catch en fonts; navigate network-first (solo cachea `res.ok`), resto cache-first con runtime fill; **bumpear `VERSION` en cada deploy**.

## LECCIONES

- **Con cámara zoom, `pointer.x/y` son de PANTALLA** → usar `pointer.worldX/worldY` para hitboxes en mundo.
- Carga perezosa = race en tests: entre `stop()` y `create()` la escena puede no existir → optional chaining.
- Conversión mundo→página en tests: `z=max(w/2560,h/1440); sx=cx+w/2+(gx-1280)*z` (no dividir por `scale.width`, que ahora es el viewport).
- Barras de stats viven en el DOM (`#fill-hunger/thirst/sleep/health`); GameState no está en `window` → los tests usan `#food-grid .food-item` y `#fill-*`. **Conservar esos selectores.**
- El toast de logro tapa `#btn-settings` → esperar a que se oculte antes de clickear.
- Save-on-pagehide pisa los saves inyectados en tests → inyectar `any_game_data` desde `/blank` del mismo origen.
- `game.scene.start()` **no detiene** la escena anterior: leer con `getScene(key)`. `isEating` vive en GameState, no en la escena.
- Módulos ES exigen MIME estricto: un Content-Type incorrecto en caché corrompe módulos → pantalla negra.
- Google Fonts css2 puede devolver URLs duplicadas → dedupe antes de `cache.addAll` ("SW installing" para siempre).
- `beforeinstallprompt` se captura a nivel de módulo (new UIManager ocurre tarde).
- Rolldown minifier usa backticks en strings y elimina claves `undefined` en JSON.
- Arranque frío en prod ~10-30 s (124 assets, caché CF fría) no es bug.
- Verificación sin imágenes: computed styles en 320/375/412/1280 + width-probe de fuentes + smoke prod (boot, controller, 0 pageerrors). Kael valida lo visual.
- Playwright headless con mouse **no dispara** pointer events en Phaser: usar touch real (CDP `Input.dispatchTouchEvent` + `hasTouch`) o `emit` como proxy.
- El cartel del tutorial (z-index 400) tapa el canvas → setear `any_tutorial_done` antes en tests de mecánicas.
