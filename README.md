Compile WinUI3 with MinGW toolchain
===================================

Try building WinUI3 program from MinGW cross compiler.

Prepare
-------
1. Download:
  - `ucrt64-gcc`, `ucrt64-gcc-c++`
  - `mingw64-filesystem`
  - `make`, `cmake`
  - `ninja` if you want
  - `unzip` `curl` `wget`
  - `dotnet`
  - `wine`

2. From project root perform
```sh
dotnet restore pkg-restore/Fetch.csproj --packages pkg-restore/packages \
        -p:EnableWindowsTargeting=true
WINMD_ARGS=(-in "$(winepath -w winui-mingw/winui-mingw/references/Windows.winmd)")
while IFS= read -r -d '' f; do
        WINMD_ARGS+=(-in "$(winepath -w "$f")")
done < <(find pkg-restore/packages -iname "*.winmd" -print0)
wine "$(find pkg-restore/packages -iname 'cppwinrt.exe' | head -n1)" \
        "${IN_ARGS[@]}" -out "$(winepath -w winrt-gen)"
```

Compile Test
------------
From `winui-mingw/winui-mingw/` perform
```sh
make check-case-inc # to workaround `Windows.h` is actually `windows.h` btw
make all
```

Cleanup
-------
Perform `make clean`. This will NOT cleanup your `/tmp` directory it used
to workaround `Windows.h` case issue.

Limitations
-----------
- Version is hardcoded, not generated. Should be stable in this way, but you
  need to replace 3 numbers to change version.
  * Automatic changes is TODO, but I don't think it's safe enough to
  * 2 Places, `pkg-restore/Fetch.csproj` and `winui-mingw/winui-mingw/Makefile`
- `make objs` and `make all` will always rebuild object files.
