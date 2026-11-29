## [0.1.20](https://github.com/nek0der/weir/compare/v0.1.19...v0.1.20) (2026-11-29)


### Features

* **agent:** support the Kiro CLI ([#394](https://github.com/nek0der/weir/issues/394)) ([4f531fb](https://github.com/nek0der/weir/commit/4f531fb09e0d8dea4567e8531033ff8b63ab5ba4))
* **surface:** pick a terminal theme for light and dark, and let the window take its colors ([#412](https://github.com/nek0der/weir/issues/412)) ([24ded17](https://github.com/nek0der/weir/commit/24ded172c94a219b9d27119077e8d29cad7345dc))


### Bug Fixes

* **agent:** build hook payloads in the runtime, so any agy payload or folder name reaches the record ([#400](https://github.com/nek0der/weir/issues/400)) ([03541b2](https://github.com/nek0der/weir/commit/03541b255744b53aeb55c70f0a4e3dd1868e0f41))
* **agent:** keep empty PATH entries when a shim looks for its agent ([#396](https://github.com/nek0der/weir/issues/396)) ([88890fb](https://github.com/nek0der/weir/commit/88890fbf535bc474cf9a776cc7150577384c7a2a))
* **agent:** place each agent's shared plugin and hooks under one lock, so launches never mix versions ([#401](https://github.com/nek0der/weir/issues/401)) ([45daf61](https://github.com/nek0der/weir/commit/45daf6128b5c5d7b21808e5bbed67ee98b2c6369))
* **changes:** open the Changes panel on its first unviewed turn, and build only the cards in sight ([#411](https://github.com/nek0der/weir/issues/411)) ([60f903d](https://github.com/nek0der/weir/commit/60f903d05aadc56a244e5f347fad824a15abcd8f))
* **demo:** show every agent Weir supports, each in a state its hooks can report ([#405](https://github.com/nek0der/weir/issues/405)) ([37f7751](https://github.com/nek0der/weir/commit/37f77517e726d40109babe6047663608a941422d))
* **sidebar:** show a row's fill as soon as it is pressed, and still open it when the click ends ([#409](https://github.com/nek0der/weir/issues/409)) ([7cefdc9](https://github.com/nek0der/weir/commit/7cefdc9e9b3721677418b48a6fb33028b4c09092))
* **support:** keep the agent check from answering trust prompts, and refuse typing while an agent waits ([#402](https://github.com/nek0der/weir/issues/402)) ([a1a7837](https://github.com/nek0der/weir/commit/a1a783797d5be082e00303a5f1d26c04bb0e1598))
* **support:** let the app decide where a posted key may land, and report one it dropped ([#398](https://github.com/nek0der/weir/issues/398)) ([c289974](https://github.com/nek0der/weir/commit/c2899748a2ffbd07e95d180e64a62b2ac5ae7381))


### Performance

* **changes:** make each turn's sort key once, and take the totals' range from the panel's list ([#408](https://github.com/nek0der/weir/issues/408)) ([053dfe5](https://github.com/nek0der/weir/commit/053dfe557dd4fecfb9c92853e5ce6649f708c03d))
* **changes:** redraw the Changes panel only when what it shows changes, not on every agent hook ([#410](https://github.com/nek0der/weir/issues/410)) ([c149f38](https://github.com/nek0der/weir/commit/c149f3832776873b2d375f46b546640e81d29a24))
* **worktree:** stop rewriting the projects on a sync that finds nothing new ([#407](https://github.com/nek0der/weir/issues/407)) ([7ed89b4](https://github.com/nek0der/weir/commit/7ed89b4f74c46c44413691e2baf251e7e30306fe))


### Refactors

* **agent:** have the hook runtime read the host for the adapters, and check that no adapter does ([#399](https://github.com/nek0der/weir/issues/399)) ([12ffb1b](https://github.com/nek0der/weir/commit/12ffb1b30f244f6e68f4c7d28ec684c1644f074a))


### Documentation

* **site:** correct the OpenCode pages, keep to what Weir does, and match the app's wording ([#397](https://github.com/nek0der/weir/issues/397)) ([61b9a19](https://github.com/nek0der/weir/commit/61b9a199b058758032e8e8604c40c76457d77ab0))

## What's Changed
* feat(agent): support the Kiro CLI by @nek0der in https://github.com/nek0der/weir/pull/394
* fix(agent): keep empty PATH entries when a shim looks for its agent by @nek0der in https://github.com/nek0der/weir/pull/396
* docs(site): correct the OpenCode pages, keep to what Weir does, and match the app's wording by @nek0der in https://github.com/nek0der/weir/pull/397
* fix(support): let the app decide where a posted key may land, and report one it dropped by @nek0der in https://github.com/nek0der/weir/pull/398
* refactor(agent): have the hook runtime read the host for the adapters, and check that no adapter does by @nek0der in https://github.com/nek0der/weir/pull/399
* fix(agent): build hook payloads in the runtime, so any agy payload or folder name reaches the record by @nek0der in https://github.com/nek0der/weir/pull/400
* fix(agent): place each agent's shared plugin and hooks under one lock, so launches never mix versions by @nek0der in https://github.com/nek0der/weir/pull/401
* fix(support): keep the agent check from answering trust prompts, and refuse typing while an agent waits by @nek0der in https://github.com/nek0der/weir/pull/402
* build(support): resolve paths before changing folders, and clean up when a script fails by @nek0der in https://github.com/nek0der/weir/pull/404
* ci(release): skip the builds only for release metadata, and fail the tests without libghostty by @nek0der in https://github.com/nek0der/weir/pull/403
* fix(demo): show every agent Weir supports, each in a state its hooks can report by @nek0der in https://github.com/nek0der/weir/pull/405
* test(support): wait for real work itself, not a short deadline, so a slow runner changes no result by @nek0der in https://github.com/nek0der/weir/pull/406
* perf(worktree): stop rewriting the projects on a sync that finds nothing new by @nek0der in https://github.com/nek0der/weir/pull/407
* perf(changes): make each turn's sort key once, and take the totals' range from the panel's list by @nek0der in https://github.com/nek0der/weir/pull/408
* fix(sidebar): show a row's fill as soon as it is pressed, and still open it when the click ends by @nek0der in https://github.com/nek0der/weir/pull/409
* perf(changes): redraw the Changes panel only when what it shows changes, not on every agent hook by @nek0der in https://github.com/nek0der/weir/pull/410
* fix(changes): open the Changes panel on its first unviewed turn, and build only the cards in sight by @nek0der in https://github.com/nek0der/weir/pull/411
* feat(surface): pick a terminal theme for light and dark, and let the window take its colors by @nek0der in https://github.com/nek0der/weir/pull/412
* test(support): wait for the palette's recent project to open, not for a 10-second deadline by @nek0der in https://github.com/nek0der/weir/pull/413
* chore(main): release 0.1.20 by @nek0der in https://github.com/nek0der/weir/pull/395


**Full Changelog**: https://github.com/nek0der/weir/compare/v0.1.19...v0.1.20

<!-- weir-source-commit: d8340342df7db4e5505b93cdfad170ece1b26a75 -->
