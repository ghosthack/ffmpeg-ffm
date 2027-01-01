# Building ffmpeg-ffm

Each platform's natives are built on that platform; stub generation runs once,
on macOS (layouts are portable across platforms for FFmpeg's public API).

macOS (arm64):

```sh
mkdir -p build/ffmpeg-8.1.2
curl -sfL https://github.com/FFmpeg/FFmpeg/archive/refs/tags/n8.1.2.tar.gz \
  | tar xz --strip-components=1 -C build/ffmpeg-8.1.2
build-natives/macos-arm64.sh     # configure/make, stage dylibs + manifest
jextract/gen-bindings.sh         # regenerate stubs (needs tools/jextract-22, see tools/README.md)
mvn install                      # installs ffmpeg-ffm + natives:macos-arm64, runs smoke tests
```

Windows (x64), from an MSYS2 MINGW64 shell: see `build-natives/windows-x64.sh`
header for prerequisites, then the same flow with `windows-x64.sh`.

Staged natives (`natives/src/main/resources/natives/`) are build outputs and
not committed; the scripts verify every shipped library resolves its
dependencies only against the staged set and the OS.
