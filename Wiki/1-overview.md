# Overview

Relevant source files

* [README.md](../README.md)
* [source/main.d](../source/main.d)
* [source/moss/client/package.d](../source/moss/client/package.d)

## Purpose and Scope

This document provides a high-level introduction to moss-d-legacy, a package manager implementation for Serpent OS written in the D programming language. It explains the system's purpose, its legacy status, the core architectural patterns, and the key subsystems that comprise the package manager.

For detailed information about specific subsystems, refer to:

* Building and installation: [Getting Started](2-getting-started)
* Detailed architecture documentation: [Architecture](3-architecture)
* Command-line interface: [CLI Commands](4-cli-commands)
* Core component implementation: [Core Components](5-core-components)

## What is moss?

moss is a transactional package manager designed for Serpent OS. It provides atomic installation and removal of software packages with full rollback capability through state management. The system implements content-addressable storage for package assets, enabling deduplication across the entire system and efficient storage utilization.

The package manager operates on `.stone` binary package files and maintains remote repository indices for package discovery and installation. It uses a plugin-based architecture to query packages from multiple sources uniformly, including installed packages, remote repositories, and local `.stone` files.

**Sources:** [README.md1-3](../README.md#L1-L3) [source/main.d1-44](../source/main.d#L1-L44)

## Legacy Status

This implementation has been superseded by a Rust rewrite. The codebase is no longer actively maintained but serves as reference documentation for the D-based implementation that preceded the current production version. The architectural patterns and design decisions documented here influenced the Rust implementation.

**Sources:** [README.md3](../README.md#L3-L3)

## System Architecture

### Entry Point and Command Routing

```mermaid
flowchart TD

main["main()<br>source/main.d"]
MossCLI["MossCLI<br>moss.client.cli"]
BaseCommand["BaseCommand<br>Abstract Pattern"]
InstallCommand["InstallCommand"]
RemoveCommand["RemoveCommand"]
SearchCommand["SearchCommand"]
InfoCommand["InfoCommand"]
ListCommand["ListCommand"]
RemoteCommand["RemoteCommand"]
InspectCommand["InspectCommand"]

main --> MossCLI
MossCLI --> BaseCommand
BaseCommand --> InstallCommand
BaseCommand --> RemoveCommand
BaseCommand --> SearchCommand
BaseCommand --> InfoCommand
BaseCommand --> ListCommand
BaseCommand --> RemoteCommand
BaseCommand --> InspectCommand

subgraph Commands ["moss.client.cli.commands"]
    InstallCommand
    RemoveCommand
    SearchCommand
    InfoCommand
    ListCommand
    RemoteCommand
    InspectCommand
end
```

The entry point at [source/main.d32-44](../source/main.d#L32-L44) configures logging based on terminal detection and delegates to `MossCLI.construct()`. The `MossCLI` class acts as the root command and routes to specialized command implementations that inherit from `BaseCommand`. Each command encapsulates the logic for a specific user-facing operation.

**Sources:** [source/main.d32-44](../source/main.d#L32-L44)

### Layered Architecture

```mermaid
flowchart TD

Commands["Command Implementations"]
MossClient["MossClient<br>Central Coordinator"]
Installation["Installation<br>Path Management"]
RegistryManager["RegistryManager<br>Dependency Resolution"]
RemoteManager["RemoteManager<br>Repository Access"]
FetchController["FetchController<br>Parallel Downloads"]
ActivePlugin["ActivePlugin<br>Installed Packages"]
RemotePlugin["RemotePlugin<br>Remote Repos"]
CobblePlugin["CobblePlugin<br>Local .stone Files"]
StateDB["StateDB<br>System States"]
InstallDB["InstallDB<br>Package Metadata"]
LayoutDB["LayoutDB<br>File Layouts"]
MetaDB["MetaDB<br>Package Info"]
SystemCache["SystemCache<br>Content-Addressable Storage"]
SystemRoot["SystemRoot<br>Installation Builder"]

Commands --> MossClient
MossClient --> RegistryManager
MossClient --> RemoteManager
MossClient --> FetchController
MossClient --> StateDB
MossClient --> InstallDB
MossClient --> LayoutDB
MossClient --> SystemCache
RegistryManager --> ActivePlugin
RegistryManager --> RemotePlugin
RegistryManager --> CobblePlugin
ActivePlugin --> InstallDB
ActivePlugin --> StateDB
RemotePlugin --> MetaDB
RemotePlugin --> RemoteManager
CobblePlugin --> MetaDB

subgraph Storage ["Storage Layermoss.client.impl"]
    SystemCache
    SystemRoot
    SystemCache --> SystemRoot
end

subgraph Database ["Database Layermoss.client.impl"]
    StateDB
    InstallDB
    LayoutDB
    MetaDB
end

subgraph Plugins ["Plugin Layer"]
    ActivePlugin
    RemotePlugin
    CobblePlugin
end

subgraph Management ["Package Management Layermoss.client.impl"]
    RegistryManager
    RemoteManager
    FetchController
end

subgraph Orchestration ["Orchestration Layermoss.client.impl"]
    MossClient
    Installation
    MossClient --> Installation
end

subgraph CLI ["CLI Layermoss.client.cli"]
    Commands
end
```

The system follows a strict layered architecture with unidirectional dependencies:

**CLI Layer**: Command implementations in the `moss.client.cli` namespace handle argument parsing and user interaction. Each command extends `BaseCommand` and receives a `MossClient` instance for system operations.

**Orchestration Layer**: `MossClient` serves as the central orchestrator, coordinating all subsystems to execute package management operations. The `Installation` class abstracts filesystem paths and manages the installation context.

**Package Management Layer**: The `RegistryManager` performs dependency resolution by querying registered plugins. The `RemoteManager` handles repository configuration and index synchronization. The `FetchController` manages parallel package downloads using worker threads.

**Plugin Layer**: Three plugin implementations provide package metadata from different sources through a uniform `RegistryPlugin` interface. This allows the registry to query installed packages, remote repositories, and local files without source-specific logic.

**Database Layer**: Four specialized databases persist different aspects of system state. `StateDB` tracks system snapshots for rollback. `InstallDB` stores metadata for installed packages. `LayoutDB` maintains file layout information. `MetaDB` provides persistent package metadata storage for plugins.

**Storage Layer**: `SystemCache` implements content-addressable storage with reference counting for deduplication. `SystemRoot` constructs new system installations by assembling cached assets into a staging area before atomic promotion to the live system.

**Sources:** [source/moss/client/package.d1-20](../source/moss/client/package.d#L1-L20)

### Module Organization

```mermaid
flowchart TD

package_d["package.d<br>Public API Facade"]
mossclient["mossclient.d<br>MossClient"]
installation["installation.d<br>Installation"]
registry["registry/manager.d<br>RegistryManager"]
statedb["statedb.d<br>StateDB"]
installdb["installdb.d<br>InstallDB"]
layoutdb["layoutdb.d<br>LayoutDB"]
metadb["metadb.d<br>MetaDB"]
systemcache["systemcache.d<br>SystemCache"]
systemroot["systemroot.d<br>SystemRoot"]
cli_root["cli.d<br>MossCLI"]
commands["commands/*.d<br>Command Implementations"]

package_d --> mossclient
package_d --> installation
commands --> mossclient

subgraph moss.client.cli ["moss.client.cli"]
    cli_root
    commands
    cli_root --> commands
end

subgraph moss.client.impl ["moss.client.impl"]
    mossclient
    installation
    registry
    statedb
    installdb
    layoutdb
    metadb
    systemcache
    systemroot
end

subgraph moss.client ["moss.client"]
    package_d
end
```

The D module structure uses a facade pattern where [source/moss/client/package.d16-20](../source/moss/client/package.d#L16-L20) publicly imports the core implementation modules. This provides a clean public API surface while organizing internal implementation details in submodules.

**Sources:** [source/moss/client/package.d1-20](../source/moss/client/package.d#L1-L20)

## Key Features

**Transactional Operations**: All package operations are planned, validated, and applied atomically. The system creates a new state snapshot before each transaction, enabling complete rollback if needed.

**Content-Addressable Storage**: Package assets are stored once per unique content hash in `/.moss/assets/`. Reference counting enables garbage collection of unused assets. Multiple packages sharing identical files consume storage for only one copy.

**Atomic Filesystem Updates**: The system uses `renameat2()` with `RENAME_EXCHANGE` to atomically swap the staging directory with the live `/usr` directory. The filesystem is never in an inconsistent state during updates.

**State Archival**: Previous system states are preserved in `/.moss/root/N/` directories, enabling rollback to any prior state tracked in `StateDB`.

**Plugin Architecture**: The `RegistryPlugin` interface allows uniform querying of packages from installed packages (`ActivePlugin`), remote repositories (`RemotePlugin`), and local files (`CobblePlugin`).

**Parallel Downloads**: The `FetchController` manages concurrent downloads with configurable worker thread count for efficient batch package fetching.

**Dependency Resolution**: The `RegistryManager` resolves package dependencies, detects conflicts, and presents resolution plans to users before execution.

## Technology Stack

**Language**: D programming language (LDC compiler >= 1.31.0)

**Build Systems**:

* DUB for development and dependency management
* Meson for production builds with static linking

**External Libraries**:

* `libmoss_core`: Core utilities and shared logic
* `libmoss_config`: Configuration management
* `libmoss_db`: Database abstractions (RocksDB backend)
* `libmoss_deps`: Dependency resolution algorithms
* `libmoss_format_binary`: `.stone` package format parsing
* `libmoss_fetcher`: Download management

**Database**: RocksDB for persistent key-value storage

**Package Format**: Binary `.stone` files with header-payload architecture and content-addressable asset storage

**Sources:** [source/main.d1-44](../source/main.d#L1-L44) [README.md1-3](../README.md#L1-L3)