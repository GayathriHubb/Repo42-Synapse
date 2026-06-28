# Synapse

A small Windows Forms desktop application written in C# targeting .NET 10 for Windows. It builds to a WinExe, uses a local Methods.dll dependency, and includes UI resources (icon, images).

## Stack
- **Language(s):** C#
- **Framework / runtime:** .NET 10.0 (net10.0-windows) + Windows Forms
- **Notable dependency:** a local Methods.dll referenced via a relative HintPath (WinFormsCL1/Methods)

## Project layout
```
Synapse.csproj      MSBuild project for the WinForms application (entry point / build manifest)
LICENSE             Repository license text
Images/             directory for image assets (currently a placeholder)
```
How it fits together: Synapse.csproj is the build manifest for the WinForms executable. The project sets UseWindowsForms and OutputType=WinExe, copies Radiation.ico into the output, and expects a prebuilt Methods.dll at a relative HintPath unless you replace that with a project reference.

## Quick start
Prerequisite: .NET 10 SDK on Windows.

From a fresh clone:
```
# build
dotnet build Synapse.csproj -c Release

# run from project
dotnet run --project Synapse.csproj -c Release

# or run the built exe
bin\Release\net10.0-windows\Synapse.exe
```

Notes:
- The csproj references Methods.dll at `..\..\WinFormsCL1\Methods\bin\Debug\net8.0-windows7.0\Methods.dll`. Provide that DLL or change the reference to a project reference before building.
- Several source folders are explicitly excluded from compilation (CarRacing, FlappyBirdGame, MultipleChoiceQuizApp, CompareImages). If you expect those features, add their source or restore them.

## License
See LICENSE

## Questions you might ask
- Where should WinFormsCL1/Methods be obtained or how should it be added as a project reference?
- Were the excluded folders (CarRacing, FlappyBirdGame, CompareImages, MultipleChoiceQuizApp) intentionally removed from this branch?
- What image/resources are required under Images/ for the app to display properly?
