# Building Qsp.FSharp

This guide helps you build the Qsp.FSharp project from source, even if you're not a developer.

## Prerequisites

Before building, you need to install the .NET SDK:

### Windows
1. Download and install [.NET SDK 3.1](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)
2. Download and install [.NET Framework 4.6.1 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net461)

### Linux / macOS
1. Download and install [.NET SDK 3.1](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)

## Building the Project

### Quick Build

Open a terminal/command prompt in the project directory and run:

**Windows:**
```cmd
build.cmd
```

**Linux / macOS:**
```bash
./build.sh
```

This will:
- Restore build tools
- Download dependencies
- Build all projects

### Build Specific Components

You can build individual components using these commands:

**Build the Language Server:**
```bash
# Windows
build.cmd -t BuildServer

# Linux/macOS
./build.sh -t BuildServer
```

**Build the CLI Tool:**
```bash
# Windows
build.cmd -t CliBuild

# Linux/macOS
./build.sh -t CliBuild
```

**Build and Run Tests:**
```bash
# Windows
build.cmd -t TestsRun

# Linux/macOS
./build.sh -t TestsRun
```

## Output Locations

After building, you'll find the compiled binaries in:
- Language Server: `src/Qsp.FSharp.LanguageServer/bin/Release/`
- CLI Tool: `src/Qsp.FSharp.Cli/bin/Release/`
- Core Library: `src/Qsp.FSharp.Core/bin/Release/`

## Common Issues

### "dotnet: command not found"
Make sure you've installed the .NET SDK and restarted your terminal.

### Build fails on Linux
Ensure `build.sh` is executable by running:
```bash
chmod +x build.sh
```

### Missing dependencies
The build script should automatically download dependencies. If it fails, try:
```bash
dotnet tool restore
dotnet paket install
```

## Getting Help

For more information about the project, see [README.md](README.md).
