# Build [Assimp](https://github.com/assimp/assimp) for Android

## Studio/Gradle

- https://developer.android.com/studio/projects/gradle-external-native-builds

```gradle
// android/app/build.gradle
android {
    // ...

    defaultConfig {
        // ...
        externalNativeBuild {
            cmake {
                // <ndk>/build/cmake/android.toolchain.cmake defines -g in ANDROID_COMPILER_FLAGS
                cFlags "-g0"
                cppFlags "-g0"
                arguments "-DCMAKE_BUILD_TYPE=Release", "-DASSIMP_BUILD_SAMPLES=OFF", "-DASSIMP_BUILD_TESTS=OFF", "-DASSIMP_BUILD_ASSIMP_TOOLS=OFF"
            }
        }
    }

    buildTypes {
        // ...
    }

    externalNativeBuild {
        cmake {
            path "path/to/assimp/CMakeLists.txt"
        }
    }
}
```

## Manual

- https://developer.android.com/ndk/guides/cmake
- https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs

```bash
$ cmake -DCMAKE_TOOLCHAIN_FILE=<ndk>/build/cmake/android.toolchain.cmake -DANDROID_NDK=<ndk> -DANDROID_ABI=<abi> -DCMAKE_BUILD_TYPE=Release
# remove -g (ANDROID_COMPILER_FLAGS defined in <ndk>/build/cmake/android.toolchain.cmake)
$ for f in $(find . -name flags.make); do sed -i 's/-g -DANDROID/-DANDROID/g' $f; done
$ make -jN assimp
$ cp bin/libassimp.so <project>/android/app/src/main/jniLibs/<abi>
```
