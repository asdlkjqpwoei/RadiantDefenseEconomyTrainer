# Radiant Defense Economy Trainer

Made by OpenAI.

A trainer for Radiant defense 2.3.2-195 developed by Hexage, Microsoft Store version.

## Runtime requirement

.NET Framework 4.8 or higher

## Feature

1. Modify the money build defense structure spent

## Build requirement

1. Visual Studio 2026 with .NET Desktop and C++ Desktop workload.
2. .NET Framework 4.8 Developer Pack
3. CMake 4.2 or higher

## Build

```powershell
cmake --preset vs2026
cmake --build --preset vs2026-release
```

If environment changes:

```powershell
cmake --fresh --preset vs2026
```

## Test

When you finished the build

```powershell
ctest --preset vs2026-release
```
