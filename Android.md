- https://github.com/assimp/assimp
- https://developer.android.com/ndk/guides/cmake

```bash
$ cmake -DCMAKE_TOOLCHAIN_FILE=<ndk>/build/cmake/android.toolchain.cmake -DANDROID_NDK=<ndk> -DANDROID_ABI=arm64-v8a -DCMAKE_BUILD_TYPE=Release
# remove -g (ANDROID_COMPILER_FLAGS defined in <ndk>/build/cmake/android.toolchain.cmake)
$ for f in $(find . -name flags.make); do sed -i 's/-g -DANDROID/-DANDROID/g' $f; done
$ make -jN assimp
$ ls -lah bin/libassimp.so 
-rwxr-xr-x 1 jpnurmi jpnurmi 16M Jul  1 19:46 bin/libassimp.so
```
