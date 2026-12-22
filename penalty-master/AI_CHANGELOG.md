# AI Modification Changelog (Penalty Master)

This log is strictly maintained by AI assistants. It serves as a reliable project history to ensure perfect continuity, bug tracking, and seamless handoffs between different AI sessions.
**Rule:** Every single structural or logical change MUST be documented here.

## [2026-12-22] Gameplay Mechanics Upgrade (AI, Fake, Panenka, Sweet Spot, Feel)
- **Адаптивний воротар (`src/characters.js`)**: `GoalkeeperAI` пам'ятає останні 5 зон ударів (`shotHistory`), зміщується у «улюблений» кут (`anticipationBiasX`), реагує швидше й точніше при 3+ повторах. Додано `resetHistory()` (викликається на рестарті та переході на рівень).
- **Робочий фейк-замах (`src/characters.js`, `src/main.js`, `index.html`)**: 1 фейк за удар (`_fakeUsedThisShot`), `triggerFakeBite(aimX)` відкриває вікно 1.15 с з уповільненою реакцією (+0.22 с) і похибкою (+0.65 м); приціл після фейку зберігається. Додано мобільну кнопку `#mobile-btn-fake` («ФЕЙК»).
- **Удар Паненки (`src/main.js`, `src/characters.js`)**: м'який парашут (`power 15–38%`, `|aimX| < 1.6`, дуга `0.30 rad`, `topSpin = 0` → перевірено реальною фізикою `Ball3D`: 1.24–1.85 м під поперечиною незалежно від `pasStat`), 65% шанс «розвести» воротаря у кут; гол → ×2 монети та ×2 престиж (`ПАНЕНКА! 👑 ×2`).
- **Sweet Spot & Overpower (`src/main.js`, `index.html`, `src/style.css`)**: золота зона `72–88%` (`#hud-power-sweetspot`) дає `PERFECT TIMING! ⚡` (×1.08 сили, +20 монет за гол); `> 92%` — `OVERPOWER! 💢` (×1.18 сили, але розброс кутів).
- **Game Feel (`src/main.js`)**: `triggerHitstop()` (45–65 мс мікро-пауза на штанзі, сейві та голі), `triggerHaptic()` (`navigator.vibrate`), живий прапорець вітру над лівою штангою та пульсуюча золота підсвітка зон `TOP CORNER` (`×2`).
- **Мобільна підкрутка (`index.html`, `src/main.js`)**: кнопки `↶` / `↷` (`#mobile-btn-curl-l`, `#mobile-btn-curl-r`) для Magnus `sideSpin` на телефонах. Кеш-бастер `?v=6`.

## [2026-12-22] Critical Bugfixes & Mobile Audit
- **window.gameAudio (`src/audio.js`)**: експортовано `window.gameAudio = gameAudio`, щоб запрацювали звуки у `matrixRun.js`, `basketball.js` та `crowdSwell()` у `main.js`.
- **Мобільна кнопка «УДАР» (`src/main.js`)**: прибрано виклик неіснуючого `activeGameInstance.startRunUp()`, замінено на коректний перехід `aiming → runup` при `power > 5`; додано `touchcancel` для `mobile-btn-kick`, `mobile-btn-q`, `mobile-btn-e`.
- **Видимість `#mobile-gamepad` (`index.html`, `src/main.js`)**: `z-index` знижено `15 → 6`; додано `updateMobileGamepadVisibility()`, яка показує геймпад лише під час активного геймплею пенальті (без відкритих `.overlay-screen`).
- **Досяжність спеццілей (`src/main.js`)**: перенесено `customTargets` на досяжні `z`-координати (`0.0–0.25`), розширено межі `wideOrHigh` (`+2.8` по X, `+2.0` по Y) і `missedGoal` (`bz < -0.6`).
- **Бонус «ВСІ ПЛЯШКИ!» (`src/main.js`)**: виправлено `remaining = allBottles.filter(t => t.active).length` (прибрано зайве `- 1`).
- **Анімації та таймери (`src/main.js`)**: додано інкремент `this.gameTime += scaledDeltaTime` у `update()`, виправлено пріоритет операторів `Math.sin(li*1.7+(this.gameTime||0))`; `resetShot()` тепер не викликається поверх жодного активного `.overlay-screen.active`.
- **Мобільні кнопки виходу (`src/style.css`)**: `#btn-matrix-back`, `#btn-basketball-back`, `#btn-shoot-back`, `#btn-pc-back` зміщено на `top: 52px; right: 12px` під `#btn-fullscreen`.
- **Інше**: `basketball.js` використовує `safeStorage` замість прямого `localStorage`; виправлено одруківки (`Голі:` → `Голи:`, `молодец` → `молодець`); версія кеш-бастера `?v=5` у `index.html`.

## [2026-08-03] FIFA-Style Game Feel (Phases 1-4)

### Ф1 — Трансляція (broadcast feel)
- **crowdSwell(boost)**: додано `AudioManager.crowdSwell(boost = 0.30)` у `src/audio.js` — плавний підйом гучності натовпу до `base + boost` за 0.5 с і спад до base за 3.2 с.
- **ГОООЛ!/СЕЙВ!**: у `PenaltyMasterGame.triggerShotResult()` (src/main.js), після `banner.classList.add('active')`, для голу додано `showCustomHitText('ГОООЛ!', '#ffd700')` + `crowdSwell(0.30)`; для текстів із «СЕЙВ»/«ВІДБИТО» — `showCustomHitText('СЕЙВ!', '#00e5ff')` + `crowdSwell(0.12)`.
- **Камера розбігу (dolly)**: у станах `'runup'` та `'kick'` (update()) камера плавно під'їжджає до м'яча: `coordinateZ += (13.2 - z) * 1.5 * dt` / `(12.4 - z) * 2.0 * dt`, `coordinateY += (1.7 - y) * 1.5 * dt`.

### Ф2 — Сок удару (punch feel)
- **Dive stretch**: при відбитті кулаком воротаря (`saveResult.type === 'punch'`, main.js ~рядок 800) воротар отримує позу `dive_low_right` або `dive_low_left` (за напрямком відбиття) замість звичайного сейву.
- **Магнус**: `BALL_MAGNUS_COEFFICIENT` у `src/config.js` збільшено 0.16 → 0.19 (помітніша підкрутка м'яча у польоті).

### Ф3 — Кар'єра (career feel)
- **Форма воротаря ±5%**: `this.keeperForm` на кожен рівень = `0.95 + Math.random() * 0.10`; у `applyLevel()` застосовується до копії пресета складності: `reactionDelay × (2 − form)`, `diveSpeed × form` (вища форма = швидший і реактивніший воротар).
- **Стрічка новин**: `NEWS_DB` (12 українських футбольних заголовків) у main.js; `renderCareerScreen()` виводить 3 випадкові у `#career-news-ticker` (index.html, екран кар'єри).
- **Форма у кар'єрі**: `#career-keeper-form` показує поточну форму воротаря (зелений ≥100%, оранжевий <100%).

### Ф4 — Фінал та UI
- **TOP CORNER ×2**: у блоці виявлення гола (main.js ~рядок 930) — якщо м'яч у межах 1.1 м від верхнього кута воріт, встановлюється `_lastShotTopCorner` (скидається у `resetShot()`); у `triggerShotResult()` нагорода за гол множиться ×2 + плашка `TOP CORNER! ×2` (#ff5e9c).
- **Шкала сили**: `#hud-power-fill` змінює колір під час зарядки: бірюза → жовта (>55%) → червона (>85%).

## [2026-08-03] Mini-Games UX (Packages A-D)

### A — Мобільний геймпад
- **CSS (style.css)**: на тач-пристроях (`@media (hover: none), (pointer: coarse)`) кнопки міні-ігор стають fixed-геймпадом по кутах екрана (66×58px, `touch-action: none`, blur): basket — рух зліва; matrix — гальмо/ривок/стрибок/слайд зліва + удар справа; shootMode/penaltyChallenge — D-pad зліва + удар справа; кнопки «вийти» — у правий верхній кут. На десктопі кнопки не змінюються.
- **Swipe у Matrix Run** (matrixRun.js): свайп по канвасу вгору — стрибок, вниз — слайд (поріг 42px); події прив'язуються в `bindEvents()` і чистяться в `unbindEvents()`.

### B — Приціл траєкторії
- **shootMode.js / penaltyChallenge.js `_renderAimReticle`**: пунктирна лінія траєкторії польоту м'яча (симуляція 160 кроків × 1/60 с із `PHYSICS_GRAVITY`, початкова швидкість = формула `kick()`: `forceMult 16 + power/100*19`) + жовтий маркер кінцевої точки (перетин сітки z≈0 або землі).
- **Drag-приціл**: `_handleTouchStart/_handleTouchMove` на canvas — переміщення прицілу пальцем (X: −0.014/px, Y: +0.011/px, з клемпами цілі); обробники в `_bindEvents`/`_unbindEvents`.

### C — Баскетбол (basketball.js)
- Зона захоплення drag мишкою 40 → 120px (тач — 180px як було).
- **Заряджений стрибок-кидок**: утримування Space → `isChargingJump`/`jumpCharge` (0..100, швидкість 240/с) → відпускання = стрибок ×(0.55..1.2); `_releaseJump()` ігнорує release, якщо м'яч уже полетів. Шкала сили над гравцем (бірюза/жовта/червона у draw()).
- Скидання зарядки в `resetBall()`; кнопка стрибка на геймпаді — миттєвий стандартний стрибок через `jump()`.

### D — Matrix Run (matrixRun.js)
- **Інерція швидкості**: `_curMult` плавно добирає ціль (0.5/1.0/1.6) зі швидкістю 8/с — гальмо/ривок без стрибків.
- **Прогресія швидкості**: базова швидкість росте до +60% до фінішу (400 м).
- **Гарантія прохідності**: перешкоди чергуються групами (hurdle/spike ↔ laser/breakable) через `_lastSpawnGroup` (75% — зміна групи) — жодних двох однакових підряд.

