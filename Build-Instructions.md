# Building from Source

The project builds cleanly on Windows using Visual Studio or MSBuild.

```powershell
git clone https://github.com/MarcusMedinaPro/TopWinPrio.git
cd TopWinPrio
msbuild TopWinPrio.sln /t:Build /p:Configuration=Release
````

Artifacts are output to:

```
TopWinPrio.CS\bin\Release\
```

## Requirements

* Visual Studio 2022 or newer
* .NET Framework 3.5 SDK (installed via Windows Features)
* Windows 10/11 build environment

> Future versions will migrate sequentially through .NET 4.8 → .NET 6 → .NET 8.

