# Maven repository for the maplibre-native LineInspector fork

This orphan branch hosts a Maven-layout artifact repository for the patched
MapLibre Android SDK built from our fork.

## What's here

    org/maplibre/gl/android-sdk-opengl/
      ├── maven-metadata.xml
      ├── 13.0.2-li.1/                                   (original fix)
      │   ├── android-sdk-opengl-13.0.2-li.1.aar         (all 4 ABIs)
      │   ├── android-sdk-opengl-13.0.2-li.1.pom
      │   ├── android-sdk-opengl-13.0.2-li.1.module
      │   └── android-sdk-opengl-13.0.2-li.1-sources.jar
      └── 13.0.2-li.2/                                   (review-fixup, current)
          ├── android-sdk-opengl-13.0.2-li.2.aar         (all 4 ABIs)
          ├── android-sdk-opengl-13.0.2-li.2.pom
          ├── android-sdk-opengl-13.0.2-li.2.module
          └── android-sdk-opengl-13.0.2-li.2-sources.jar

## What's the fix

Each `-li.N` is upstream MapLibre Android 13.0.2 plus a patch to
`src/mbgl/renderer/image_manager.{cpp,hpp}` that guards the
`ImageManager::checkMissingAndNotify` scheduled callback against
use-after-free. Source is on the matching
[`android-v13.0.2-li.2`](https://github.com/lineinspector/maplibre-native/tree/android-v13.0.2-li.2)
branch (current) / [`-li.1`](https://github.com/lineinspector/maplibre-native/tree/android-v13.0.2-li.1)
branch (historical).

## How to consume from Gradle

    allprojects {
        repositories {
            maven {
                url 'https://raw.githubusercontent.com/lineinspector/maplibre-native/maven-repo/'
            }
        }
    }

Then override the version in `gradle.properties`:

    org.maplibre.reactnative.nativeVersion=13.0.2-li.2
    org.maplibre.reactnative.nativeVariant=opengl

In our mobile app this is done via
`apps/mobile/plugins/with-patched-maplibre.js`.

## Remove this when

The fix has landed in an upstream `maplibre-native` release we can consume
directly from Maven Central. Drop the plugin, drop this branch.
