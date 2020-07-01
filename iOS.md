# Build [Assimp](https://github.com/assimp/assimp) for iOS

https://github.com/assimp/assimp/tree/master/port/iOS

## Fix build.sh
```diff
diff --git a/port/iOS/build.sh b/port/iOS/build.sh
index f118c45c..22808816 100755
--- a/port/iOS/build.sh
+++ b/port/iOS/build.sh
@@ -89,7 +89,7 @@ build_arch()
     
     if [[ "$BUILD_SHARED_LIBS" =~ "ON" ]]; then
        echo "[!] Moving built dynamic libraries into: $BUILD_DIR/$1/"
-       mv ./lib/*.dylib  $BUILD_DIR/$1/
+       mv ./bin/*.dylib  $BUILD_DIR/$1/
     fi
     
     echo "[!] Moving built static libraries into: $BUILD_DIR/$1/"
```

## Build a fat shared library
```bash
port/iOS $ ./build.sh --shared-lib # --archs=arm64
cp lib/iOS/libassimp-fat.dylib <project>/ios/libassimp.dylib
```

## Open in Xcode
```bash
open iOS/Runner.xcworkspace
```

## Embed Assimp
- General -> Frameworks, Libraries, and Embedded Content
  - Add Other... -> Add Files... -> `libassimp.dylib`
- Build Phases -> Link Binary With Libraries
  - Remove `libassimp.dylib`
