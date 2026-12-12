# Liquid Glass bottom tab bar — analysis and implementation plan

Status: **superseded by the fork's own implementation** (see the note below).
Prepared: 2026-12-12. Author: analysis pass over the repository and the user-supplied TikTok bundle.

> **Update, same day:** while preparing the build, the fork turned out to already ship the whole
> feature this plan set out to build: `SeeThroughBottomBar` and `FloatingBottomBar` draw the tabs
> on a floating see-through pill, `LiquidGlassBottomBar` makes it glass, `GlassLens` is the glass
> droplet that slides to the picked tab, `GlassVideoBlur` reads the strip of video back from the
> player's surface and frosts it (with a plain-glass fallback where there is no surface to read,
> which covers the SurfaceView case), `GlassRefraction` bends the blurred video at the rim on
> Android 13+ and `GlassEdgeLight` lights the rim — each behind its own in-app switch on the
> Feed screen page. What was missing was the "on by default" half of the request: the switches
> all started off. The build on this branch turns the stack on by default (`Settings`,
> `settings-defaults.json`, the three glass tests, the changelog) and ships the bundle; the plan
> below is kept for its component table, hook inventory and build notes, not as the route taken.

The scope is fixed by the request: **turn only TikTok's bottom tab bar into an iOS-style
"Liquid Glass" material, on by default, with an adjustable tint; everything else stays as it
is.** This document records what was verified, where the bar really lives on the declared
build, what the bundle already hooks, and the exact plan for the change.

---

## 1. Target build, verified against the actual APK

The bundle declares one TikTok build (`patches/src/main/kotlin/app/morphe/patches/shared/compat/AppCompatibilities.kt`):

| Fact | Value |
| --- | --- |
| Package | `com.zhiliaoapp.musically` |
| Declared version | **48.2.1** |
| Declared version code | **2024802010** |
| Signer (SHA-256, CN=musical.ly) | `9041803e…2ab5ba` |

Note: `README.md` still says 48.1.3 in its download links; the code is authoritative — every
per-build table (`ACCENT_TOKENS`, `DARK_BACKGROUND_COLORS`, `SURFACE_STYLE_ITEMS`,
`ACCENT_ICONS`, `ACCENT_BADGES` in `misc/theme`) lists entries only for 48.2.1, and
`AppCompatibilities.tiktok()` carries 48.2.1 only. The README link is stale.

The user-supplied bundle was downloaded, unpacked and parsed:

| Fact | Value |
| --- | --- |
| File | `com.zhiliaoapp.musically_48.2.1-2024802010_2arch_7dpi_25lang_72feat_2af6adf010278d3221ae2b8713fd28e0_apkmirror.com.apkm` (361 MB) |
| SHA-256 | `b3bd5f726a5e18ccd736f630846c6dbc3e6ca4a80c4f59442df054fc70110faa` |
| `base.apk` SHA-256 | `522e6a39d12dc3af5683f5fee5f7da9bbd3be8bcc28897e0fa748106d8096c86` |
| Manifest (`pyaxmlparser`) | package `com.zhiliaoapp.musically`, versionName **48.2.1**, versionCode **2024802010**, minSdk 23, targetSdk 36 |

**It is exactly the declared build.** It is an APKMirror split bundle (`.apkm`, 113 entries,
2 ABIs). Two consequences:

- Patch it in Morphe Manager, not the desktop CLI merge — `renamedPathCollisions` in
  `misc/theme/AmoledThemePatch.kt` documents that a CLI-merged split bundle can drop thousands
  of clash-named resources and crash at launch.
- The bundle doubles as a **fixture**: it can sit in the folder `HUSHFEED_FIXTURE_DIR` points
  at, so the fixture-holding anchor tests (`TikTokPatchAnchorsMatchFixturesTest`,
  `BottomBarHeightAnchorsTest`, …) run against the very APK users get.

The APK was used locally only and is **not committed anywhere** — see §10.

---

## 2. Where the bottom tab bar really is on 48.2.1 (decompiled evidence)

Every name below was read out of the supplied APK's dex files (androguard scan; the scan
scripts are local, not committed). This is the component map the implementation must use, so
no hook is guessed:

| Component | Class / method on 48.2.1 | Evidence |
| --- | --- | --- |
| Tab icon view (one per bottom tab, holds icon + label + badges) | **`LX/04zU;`** — `extends android.widget.FrameLayout`, 73 methods, 25 fields | Has all seven fingerprinted members: `setTitleText(CharSequence)V`, `setIconTabLogic(LX/03oe;)V`, `getIconData()LX/03na;`, `setCountDotVisibility(I)V`, `setTabDotVisibility(I)V`, `getCountDotView()Landroid/widget/TextView;`, `getRedDotVIew()Landroid/widget/ImageView;` (the `VIew` typo included) |
| Icon data (carries the tab tag) | **`LX/03na;`**, superclass `LX/03UL;`, ctor `(Context, String, String, LX/0871;)V` | The superclass takes `(Context, String, String)` — the base that stores the tag, exactly as `BottomTabLabels.kt` derives it |
| Tab logic (writes the label view) | **`LX/03oe;`** (38 methods) | Passed to `LX/04zU;->setIconTabLogic` |
| Tab model lists (what fills the bar) | **`Lcom/ss/android/ugc/aweme/main/assems/tabs/TabAbilityAssem;`** (85 methods): bottom fillers `bt()V` and `ct()V` carry `scene_get_bottom_tab`; top fillers `et()V` and `ft()V` carry `scene_get_top_tab`; a cache/rebuild helper `LX/07jP;-><clinit>()V` carries both | `TopTabModelListFingerprint` / `BottomTabModelListFingerprint` match these by the `isTabModelList` shape check, not by name |
| Bar + page layout inflaters | `Lcom/by/andInflater/homepage_common_fragment_main_page;`, `…_opt;`, `Lcom/by/andInflater/homepage_common_activity_main;` (classes.dex, 2 methods each: the `(Context, ViewGroup, boolean) -> View` inflater) | `BottomBarHeight.kt` sizes the bar from the first dimension these read; the bar is a 47 dp dimension (`TIKTOK_DP = 47`), screens leave a nav static computed from `LowScreenOptimizeABImpl` (+49 dp typical), and 47/45 dp literals pin the divider/stub above the bar |
| Icon-set experiment read | **`LX/088p;->invoke()Ljava/lang/Object;`** holding `new_bottom_tab_icon2` | `BottomTabIconVersionFingerprint` (lambda named `invoke`, returns `Object`) |
| Inbox bubble over the tab | **`LX/0CGd;->LJJIIJ()V`** holding `showBubble start` | `InboxNoticeBubbleFingerprint` (was `LX/0CxD;` on 47.1.4 — renamed again, as expected) |
| LIVE placement checks | `Lcom/bytedance/tiktok/homepage/mainfragment/toolbar/LiveIconGenerator;` (39 methods, unobfuscated) | `LiveBottomTabCheckFingerprint`, `LiveTopTabModeFingerprint` |

Also verified present: `tab_fcp_config_v2` (the App AB typed object that offers the bottom-bar
layout — the Discover-tab ride), `tab_fcp_backup_config`, `TopTabLayoutAbility`,
`TabChangeManager`.

Two structural facts matter for Liquid Glass:

1. **The bar is built in code, not XML.** The tab bar and its cells come from the
   `com.by.andInflater.*` precompiled inflaters and from `LX/04zU;` instances, so a
   resource-only change (a translucent `drawable`) cannot produce the material; the container
   view itself has to be restyled at runtime. This is why the plan touches code, though it
   adds no behavior to anything but the bar.
2. **The container is reachable without any new fingerprint.** `FeedTabNavigationPatch` already
   hands every tab cell to the extension (`barCellConstructor` + `holdBarCellContent()` →
   `BottomBarHeight.onBarCell(View)`), and `LX/04zU;` is a `FrameLayout` whose parent chain is
   the bar itself. Walking up one or two parents from the first reported cell finds the bar
   container at runtime; a strict check (expected child count/geometry, verified against the
   inflater-built root) decides whether the walk is safe, and a miss is a clean no-op.

---

## 3. What the bundle already hooks (build on it, don't duplicate)

`FeedTabNavigationPatch` (`misc/navigation`) plus its extensions already touch every piece of
the bar, all behind the declared-build anchor tests:

- **Tab model**: `filterBottomTabs` / `filterTopTabs` on the `TabAbilityAssem` getters.
- **Tab cells**: the icon view's constructor hands the finished cell to
  `BottomBarHeight.onBarCell(View)` (`holdBarCellContent`).
- **Labels**: `BottomTabLabels.tabCreated(View, String)` + `labelCreated(View, TextView)`;
  runtime behavior is enforced by a per-frame `OnPreDrawListener` `Keeper`, which is the
  idiomatic way this bundle re-applies runtime styling however TikTok rewrites a view.
- **Badges**: `TabBadges` answers `setCountDotVisibility` / `setTabDotVisibility`; the bubble
  has its own early return.
- **Bar height**: `BottomBarHeight` rewrites the 47 dp dimension reads, the above-bar
  literals and the nav statics, and re-lays each cell's children.
- **Icon set**: `BottomTabIcons.version()` answers before TikTok's `new_bottom_tab_icon2`
  read.
- **Settings plumbing**: `SettingsStatusLoadFingerprint` + `SettingsStatus.enable*` light up
  sections; options live in `app.morphe.extension.tiktok.settings.Settings` and render in
  Hushfeed settings (L10n'd); in-app switches and pickers exist as precedents
  (`AmoledThemeSwitch`, `AccentPick`).

Liquid Glass therefore needs **no new bytecode fingerprints for the view side at all**: it
reuses the reported cell (`onBarCell`) and, if one extra anchor proves necessary for the bar
root, a single additional hook beside the existing ones in the same inflater methods that
`bottomBarHeightSites` already resolves. Everything else is extension-side Java and settings.

---

## 4. What "Liquid Glass" means here (visual spec)

iOS 26's material, reduced to what survives on Android inside one View:

- **Backdrop blur** behind the bar: `RenderEffect.createBlurEffect(radius)` applied with
  `View.setRenderEffect` on the bar container (API 31+; Android 12 and up is the whole
  relevant population for real blur).
- **Translucent tint** over the blurred backdrop: a rounded background drawable
  (`hushfeed_liquid_glass_*` resource names, the `AMOLED_RESTORE_PREFIX` convention) filled
  with the picked color at a strength the user adjusts — the "sắc độ" requirement.
- **Shape**: continuous-rounded top corners on the container; the bar keeps its own height
  (47 dp default; the existing height option still works and the material follows it,
  because the material is painted on the container, not on the 47 dp literal).
- **Not changed**: tab icons, labels, badges, tap behavior, long-press behavior, the bubble —
  they sit on top of the material untouched; selected-tab styling stays TikTok's.

Fallback: on API 23–30 (minSdk is 23) there is no blur; the container gets the same rounded
translucent tint without the backdrop blur, which reads as a plain frosted bar. This keeps
the patch safe on old devices instead of crashing or looking broken.

---

## 5. Implementation plan

### Phase A — patch side (`patches/src/main/kotlin/app/morphe/patches/tiktok/misc/navigation/`)

1. New `LiquidGlassBar.kt`, a `bytecodePatch` named e.g. "Liquid Glass tab bar":
   - `category("Interface")`, `compatibleWith(*AppCompatibilities.tiktok())` (TikTok only —
     Lite's bar has none of these hooks), `dependsOn(settingsPatch, sharedExtensionPatch)`,
     and it **must not** depend on or modify `feedTabNavigationPatch`; it only consumes the
     same anchor objects. If sharing the resolved anchors across patches is cleaner, the
     dependency is added in the direction `liquidGlass → feedTabNavigation`, so the anchor
     tests that hold the cell constructor keep holding it.
   - Reports the bar container to the extension: after the existing
     `barCellConstructor(cell)` resolution, inject a one-shot
     `invoke-static {p0}, Lapp/morphe/extension/tiktok/navigation/LiquidGlassBar;->tabCellAttached(Landroid/view/View;)V`
     beside (not inside) the existing `holdBarCellContent` hook — a separate injected call in
     the same constructor return, so the two features stay independently revertible.
   - `default = true` — the patch ships on; the in-app switch can turn it off (the request:
     "bật mặc định").
2. Option set (all runtime-readable, no re-patch needed to adjust):
   - `liquidGlassEnabled` (boolean, default true) — also as an in-app switch.
   - `liquidGlassTint` (colorOption with presets, default a neutral glass white/black pair —
     presets: Clear, Snow, Ink, Slate + custom hex; in-app picker like `AccentPick`).
   - `liquidGlassTintStrength` (0–100 slider semantics as the bundle's options do it; stored
     as string/int, default 60).
   - `liquidGlassBlur` (three-step: Low / Medium / High, default Medium).
   - Follow the `inAppPicker`/`inAppSwitch` memory-escape hatches that `AccentColorPatch` and
     `AmoledThemePatch` established (32-bit Manager OOM note).
3. `SettingsStatusLoadFingerprint.method` gets
   `SettingsStatus;->enableLiquidGlass()V` so the settings section shows only when wired.

### Phase B — extension side (`extensions/tiktok/src/main/java/app/morphe/extension/tiktok/navigation/LiquidGlassBar.java`)

1. `tabCellAttached(View cell)`: walk up from the cell to the bar container (1–2 parents),
   validating against strict expectations (container holds several `LX/04zU;`-shaped
   children of equal width, container height ≈ bar height the `BottomBarHeight` rewrite
   produces). First qualifying container wins; `WeakHashMap`-registered so a rebuilt bar
   re-reports. Any doubt = no-op with a `Logger.printDebug` line, never a crash.
2. Restyle the container once per attach and re-check per frame (a `Keeper`-style
   `OnPreDrawListener`, same idempotency rules as `BottomTabLabels`):
   - rounded background drawable with the tint color at the strength;
   - `setRenderEffect(blur)` on API 31+; cleared when the switch turns off;
   - `setClipToOutline(true)` and an outline provider for the rounded corners;
   - nothing else on the container is modified — insets, children, listeners stay TikTok's.
3. React live to the settings and to `BottomBarHeight` changes (a height change re-lays the
   bar; the material's own height follows the container, so nothing special is needed, but
   the tint must survive TikTok's container-background resets — hence the per-frame check).
4. Never touch: `moved`/`drawn` state of `BottomBarHeight`, the cells, the labels, the
   badges. The two extensions interact only through views, read-only.

### Phase C — settings and L10n

- `Settings` gains `LIQUID_GLASS_ENABLED`, `LIQUID_GLASS_TINT`, `LIQUID_GLASS_TINT_STRENGTH`,
  `LIQUID_GLASS_BLUR`; entries land under the existing "Look" group (L10n strings via
  `scripts/gen-l10n.py`).
- The tint picker follows `AccentPick`'s pattern (presets + custom code, in-app, no re-patch).

### Phase D — resources

- `hushfeed_liquid_glass_background.xml` (rounded rect, tint placeholder) — names prefixed
  `hushfeed_` per the repo's collision-avoidance convention; added under
  `extensions/tiktok/src/main/res/` if the extension carries drawables, else generated by
  the patch the way `wallpaperIconDrawable` does. Decided at implementation time; both
  routes exist in the codebase.

### Phase E — tests (repo's own gates)

- Anchor test in the `Look` nativeTest area (`misc/navigation`): holds the injected call to
  the cell constructor's return on the fixture, like `BottomBarHeightAnchorsTest` does.
- `LiquidGlassBar.java` unit-testable logic (container walk validation, tint math, blur step
  mapping) follows the extension test conventions (`resetForTests` pattern in
  `BottomBarHeight`).
- `HUSHFEED_FIXTURE_DIR` = the folder holding the verified `.apkm` (§1), so every fixture
  test runs against 48.2.1 itself.

### Explicitly out of scope (the "everything else stays" guarantee)

No change to: the feed, the top tabs, badges, labels, icons, heights (existing option
untouched), refresh behavior, start page, back behavior, and no new fingerprints beyond the
one optional bar-root hook beside existing ones. A review of the final diff should show
touch points confined to `misc/navigation` (new patch), the extension's `navigation` package,
settings registration, L10n and one drawable.

---

## 6. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| R8 renames the cell class every build | We never name it: the container comes from the already-fingerprinted cell constructor. The optional bar-root hook is shape-checked; on an undeclared build it degrades to no material, not a broken bar. |
| Per-frame restyle cost | Restyle is one background swap + one `setRenderEffect` call, idempotent (no-op when nothing changed), and only while the switch is on. Blur radius capped (High ≈ 40 px) — GPU-side, no SDK allocs per frame. |
| Blur over a live-scrolling backdrop on old GPUs | API gate (31+) plus the three-step radius; Low exists for weak devices; API < 31 gets tint without blur. |
| TikTok repaints the container background (theme change, AMOLED switch) | Per-frame `Keeper` re-applies, exactly how label visibility survives TikTok's rewrites today. |
| Interaction with `BottomBarHeight` | Material paints the container; height moves the container's content, not the material code path. Both on = material follows whichever height. Covered in the manual matrix. |
| Bubble (`LX/0CGd;`) floats over Inbox — drawn over or clipped by the container's outline? | The bubble is a separate window-level/overlay view in TikTok's own hierarchy; verified during implementation on the fixture and, if it sits inside the container, the outline provider is adjusted so nothing is clipped. Flagged as the one visual unknown to test on device. |
| Split-bundle resource quirks | No resource table edits are required for the core feature (runtime drawable from code is the default route), sidestepping the `renamedPathCollisions` class of failures entirely. |

---

## 7. Test and validation plan

1. `./gradlew :patches:nativeTestLook` (plus `:patches:test`) green on the fixture.
2. Patch the verified `.apkm` in Morphe Manager → install → matrix:
   - light / dark / AMOLED dark mode;
   - bar heights: TikTok's 47, Short 44, Tall 52, Taller 56 — material follows;
   - tab switching, badge arrival, Inbox bubble show, hold-Home settings shortcut still work;
   - Liquid Glass switch off → bar visually back to TikTok's (same acceptance as AMOLED's off);
   - tint presets + custom hex + strength 0/60/100;
   - API levels: one Android 12+ device/emulator (blur) and one Android 11 (fallback tint).
3. "Everything else unchanged" check: `git diff` review — only the files listed in §5;
   `patches-list.json` regenerated via `generatePatchesList`; bundle verified by
   `:patches:verifyBundle`.

---

## 8. Build and patch workflow (as the repo does it)

- Bundle: `./gradlew :patches:buildAndroid` → `patches/build/release/patches-<version>.mpp`
  (+ `bundle.sha256`); reproducible; optionally signed with `HUSHFEED_BUNDLE_SIGNING_KEY`
  (public half: `morphe-signing.pub`). Version currently 0.87.0 (`gradle.properties`).
- Verify a bundle: `./gradlew :patches:verifyBundle -PpatchBundle=<path>`.
- Apply: Morphe Manager ≥ 2.10.2 with the bundle as source (141 Simple / 17 Expert patches),
  or CLI:
  `java -jar morphe-desktop-all.jar patch -p patches.mpp -e "Liquid Glass tab bar" -OliquidGlassEnabled=true tiktok.apk`
- The `.apkm` goes through Manager, never the CLI merge (§1).
- There is **no GitHub Actions workflow in this repo** (`.github/` holds only `FUNDING.yml`
  and issue templates); release flow is the `scripts/release/release.ps1` path with
  `scripts/pre-push.ps1` as the gate. Any CI suggestion is a separate decision, not part of
  this feature.

---

## 9. Open questions (need the owner's word before code)

1. Tint presets: is the proposed set (Clear / Snow / Ink / Slate + custom hex) right?
2. Default tint strength 60 and blur Medium — acceptable defaults for "bật mặc định"?
3. Should the **selected** tab get an extra glass "pill" highlight (an iOS detail), or does
   that violate "everything else stays as it is"? Proposed answer: no — strict reading of the
   request; the pill can be a later option.
4. Does the feature need to respect a future AMOLED-style "restore" resource dance, or is the
   in-app switch enough? Proposed: switch is enough (no resource restore needed — the
   material lives on the container, not in the theme).

---

## 10. APK handling policy (kept, enforced)

- The verified bundle lives outside the repository (`/tmp` on the analysis machine) and is
  **never committed** — the request's "không commit APK".
- `.gitignore` excluded `*.apk` but not `*.apkm`; this push adds `*.apkm` so a local fixture
  copy can never be staged by accident.
- Provenance of the analyzed file is pinned by the SHA-256 values in §1 so any later claim
  about "the 48.2.1 APK" can be checked against them.
