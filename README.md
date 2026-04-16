# maplibre-native fork — LineInspector patch

Minimal fork of [`maplibre/maplibre-native`](https://github.com/maplibre/maplibre-native)
carrying a single patch on top of Android release
[`android-v13.0.2`](https://github.com/maplibre/maplibre-native/releases/tag/android-v13.0.2).

This repository only hosts the patch (source + binary) — it is not a full
source mirror. Go to upstream for the rest of the tree.

## Branches

- [`android-v13.0.2-li.1`](https://github.com/lineinspector/maplibre-native/tree/android-v13.0.2-li.1)
  — the two patched source files plus the diff against upstream 13.0.2.
- [`maven-repo`](https://github.com/lineinspector/maplibre-native/tree/maven-repo)
  — pre-built AAR (all four ABIs) in Maven-standard layout. Served as a
  Maven repository via
  `https://raw.githubusercontent.com/lineinspector/maplibre-native/maven-repo/`.

## What the patch does

`ImageManager::checkMissingAndNotify` schedules a `removePendingRequests`
callback via `Scheduler::bindOnce`. Upstream captures `this` by raw pointer.
When the Renderer / ImageManager is destroyed while the callback is still
queued on the Android render thread, the next invocation locks a destroyed
`std::recursive_mutex` and aborts:

    FORTIFY: pthread_mutex_lock called on a destroyed mutex
    std::__ndk1::recursive_mutex::lock()
    mbgl::android::MapRendererRunnable::run

The fix makes `ImageManager` inherit `std::enable_shared_from_this` (it is
already owned by `std::shared_ptr` via `RenderOrchestrator::imageManager`)
and captures `weak_from_this()` inside the callback. The callback bails
out before locking if the ImageManager is gone.

## Reproduction

Android 16 on a Pixel 7a, `maplibre-native 13.0.2` +
`@maplibre/maplibre-react-native 11.0.0-beta.30`, release build, React
Native New Architecture: open the real map screen, wait for
`onStyleImageMissing` to queue a callback (icons not yet loaded), then open
a `@react-navigation/drawer`. On some devices the drawer's
Reanimated-driven parent layout triggers a `SurfaceView` destroy/recreate
cycle, which runs `MapRenderer::onSurfaceDestroyed -> resetRenderer ->
Renderer dtor -> ImageManager dtor`. The next queued `MapRendererRunnable`
then crashes.

## Upstream status

PR open at <https://github.com/maplibre/maplibre-native/pull/TODO>.

Once merged and released, this repo can be retired — consumers go back to
the upstream `org.maplibre.gl:android-sdk-opengl` coordinate.

## Consumers

This fork is consumed by the [Line Inspector mobile
app](https://github.com/lineinspector/li-platform) via the Expo config
plugin at `apps/mobile/plugins/with-patched-maplibre.js`.
