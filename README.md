# msys2-argv-fix

Fixes two common problems with command-line arguments in MSYS2, including Git Bash on Windows.

## Long commands get cut short

When a Windows program runs a long script through `bash -c`, part of the script can silently disappear. The command may even finish successfully.

This comes from an [8192-character buffer in Cygwin's globbing code](https://cygwin.com/pipermail/cygwin/2014-May/215372.html), which MSYS2 uses even for quoted arguments.

`msys2-argv-fix` recovers the full command line and passes individual arguments literally. For example, `find . -name "*.txt"` receives the pattern itself. To expand a wildcard into a list of files, let the shell do it: `bash -c "grep pear *.txt"`.

## Arguments get mistaken for paths

Git Bash can turn `cmd /c` into `cmd C:/`, or rewrite an API endpoint like `/api/users` into a local Windows path.

Setting `MSYS2_ARG_CONV_EXCL=*` disables path conversion altogether, but then Windows programs can no longer understand paths like `/c/Windows`.

`msys2-argv-fix` takes a more selective approach. It converts arguments that look like local paths and actually exist. You can still use `MSYS2_ARG_CONV_EXCL` to exclude specific arguments.

For files that haven't been created yet, use a Windows path such as `C:/work/output.txt`.

## Installation

```sh
scoop bucket add zetaloop https://github.com/zetaloop/zetaloop
scoop install zetaloop/msys2-argv-fix
```

The x64 DLL loads through `LD_PRELOAD` and patches the MSYS2 runtime in memory.
