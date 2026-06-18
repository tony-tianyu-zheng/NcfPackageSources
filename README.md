<img src="https://github.com/user-attachments/assets/f4377f39-7f2d-4030-84e1-1095c07f3e84" alt="NeuCharFramework" width="300">

# NcfPackageSources

[![Build Status](https://mysenparc.visualstudio.com/NCF-and-PackageResources/_apis/build/status/NeuCharFramework.NcfPackageSources?branchName=master)](https://mysenparc.visualstudio.com/NCF-and-PackageResources/_build/latest?definitionId=48&branchName=master)

This repository contains the core source packages behind the official NeuCharFramework (NCF) template and its foundational NuGet libraries.

When you build applications with [NCF](https://github.com/NeuCharFramework/NCF), these packages provide the underlying infrastructure and core capabilities. In most cases, application developers only need to reference the packages. This repository is intended for contributors, maintainers, and teams that want to inspect, debug, or extend the underlying implementation.

Official Website: [https://www.neuchar.com/](https://www.neuchar.com/)

Documentation: [https://doc.ncf.pub/](https://doc.ncf.pub/)

## Table of Contents

- [Overview](#overview)
- [Development Environment](#development-environment)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Module Loading Order](#module-loading-order)
- [Available NuGet Packages](#available-nuget-packages)
- [Contributing](#contributing)
- [License](#license)

## Overview

NcfPackageSources is the source-of-truth repository for the official NCF core packages. It is useful when you need to:

- inspect framework internals
- debug the source behind package behavior
- modify or extend official base libraries
- understand how modules are structured and loaded

## Development Environment

- Visual Studio 2019+ or the latest VS Code
- [.NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)

Supported databases:

- SQLite
- MySQL
- SQL Server (2012+)
- PostgreSQL
- Oracle
- DM

## Quick Start

1. Clone the repository

```bash
git clone https://github.com/NeuCharFramework/NcfPackageSources.git
```

2. Open the solution

```bash
cd NcfPackageSources
start NcfPackageSources.sln  # Windows
open NcfPackageSources.sln   # macOS
```

3. Restore packages

```bash
dotnet restore
```

4. Restore workloads if needed

```bash
dotnet workload restore
```

5. Build and run

```bash
dotnet build
dotnet run
```

## Project Structure

| Folder | Description |
| --- | --- |
| `src/Basic` | Required official base libraries, usually prefixed with `Senparc.Ncf.` |
| `src/Extensions` | Optional extension packages, usually prefixed with `Senparc.Xncf.` |
| `src/Extensions/System` | System modules used by the framework itself |
| `src/Extensions/NeuChar` | Business-facing or ecosystem modules under the NeuChar stack |

## Module Loading Order

The framework loads core libraries first, then system modules, and finally optional business modules and extensions. This structure helps keep dependencies stable and makes it easier to expand functionality without tightly coupling application modules to framework internals.

## Available NuGet Packages

This repository backs the official package ecosystem used by NCF and related modules. Package names generally follow the conventions:

- `Senparc.Ncf.*` for core framework packages
- `Senparc.Xncf.*` for modular extensions

## Contributing

Contributions are welcome. If you want to improve framework internals, add compatible extensions, or help maintain official packages, please open an issue or submit a pull request with a clear explanation of the change.

## License

Apache License 2.0
