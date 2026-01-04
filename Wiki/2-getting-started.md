# Getting Started

Relevant source files

* [.gitmodules](../.gitmodules)
* [dub.json](../dub.json)
* [meson.build](../meson.build)
* [source/moss/client/cli/inspect.d](../source/moss/client/cli/inspect.d)
* [source/moss/client/cli/install.d](../source/moss/client/cli/install.d)
* [source/moss/client/cli/package.d](../source/moss/client/cli/package.d)

This page guides you through building moss from source, configuring your environment, and running your first commands. It covers the minimum steps needed to get moss operational on your system.

For detailed build system architecture, see [Build System Details](6.1-build-system-details). For comprehensive command documentation, see [CLI Commands](4-cli-commands). For understanding the underlying architecture, see [Architecture](3-architecture).

---

## Prerequisites

moss requires the following dependencies to build and run:

| Dependency | Minimum Version | Purpose |
| --- | --- | --- |
| LDC (LLVM D Compiler) | 1.31.0 | D language compiler |
| Meson | Latest | Primary build system |
| libmoss subproject | 1.2.0+ | Core moss libraries |

The build system enforces the LDC version requirement at configuration time [meson.build11-13](../meson.build#L11-L13)

**Sources:** [meson.build1-13](../meson.build#L1-L13) [dub.json14-16](../dub.json#L14-L16)

---

## Build System Overview

moss uses a dual build system approach with Meson as the primary build tool and DUB for development convenience:

```mermaid
flowchart TD

SOURCES["moss_sources<br>~25 .d files"]
SUBMODULE["serpent-style<br>Git Submodule"]
LIBCONFIG["libmoss_config"]
LIBCORE["libmoss_core"]
LIBDB["libmoss_db"]
LIBDEPS["libmoss_deps"]
LIBFORMAT["libmoss_format_binary"]
LIBFETCHER["libmoss_fetcher"]
MESON["meson.build<br>Primary Build"]
DUB["dub.json<br>Development"]
EXE["bin/moss<br>Executable"]

SOURCES --> MESON
SOURCES --> DUB
SUBMODULE --> DUB
LIBCONFIG --> MESON
LIBCORE --> MESON
LIBDB --> MESON
LIBDEPS --> MESON
LIBFORMAT --> MESON
LIBFETCHER --> MESON
MESON --> EXE
DUB --> EXE

subgraph Output ["Output"]
    EXE
end

subgraph subGraph2 ["Build Systems"]
    MESON
    DUB
end

subgraph subGraph1 ["libmoss Dependencies"]
    LIBCONFIG
    LIBCORE
    LIBDB
    LIBDEPS
    LIBFORMAT
    LIBFETCHER
end

subgraph subGraph0 ["Source Tree"]
    SOURCES
    SUBMODULE
end
```

**Diagram: Build System Structure**

The Meson build statically links six libmoss subprojects into the final executable [meson.build16-40](../meson.build#L16-L40) while DUB uses a path dependency to `../libmoss` [dub.json17-20](../dub.json#L17-L20) Static linking (`--link-defaultlib-shared=false`) ensures the binary has minimal runtime dependencies [meson.build98](../meson.build#L98-L98)

**Sources:** [meson.build1-100](../meson.build#L1-L100) [dub.json1-23](../dub.json#L1-L23) [.gitmodules1-4](../.gitmodules#L1-L4)

---

## Building with Meson (Recommended)

Meson is the production build system. The basic build workflow is:

```
# Configure the build
meson setup builddir

# Compile
meson compile -C builddir

# Install (optional)
meson install -C builddir
```

The build produces the `moss` executable in `builddir/moss`. The Meson configuration:

1. Validates LDC compiler version [meson.build10-13](../meson.build#L10-L13)
2. Configures libmoss subproject with binary format support [meson.build16-22](../meson.build#L16-L22)
3. Links all libmoss components statically [meson.build82-89](../meson.build#L82-L89)
4. Compiles 25+ source files from `source/` [meson.build42-76](../meson.build#L42-L76)
5. Sets up string import paths for compile-time data [meson.build97](../meson.build#L97-L97)

**Sources:** [meson.build1-100](../meson.build#L1-L100)

---

## Building with DUB (Alternative)

DUB provides a simpler build process for development:

```
# Build
dub build

# Build and run
dub run -- [arguments]
```

The DUB configuration is minimal, requiring only the `../libmoss` path dependency [dub.json17-20](../dub.json#L17-L20) The executable is placed in `bin/moss` [dub.json10](../dub.json#L10-L10) DUB also includes the `serpent-style` submodule for shared utilities [.gitmodules1-4](../.gitmodules#L1-L4)

**Sources:** [dub.json1-23](../dub.json#L1-L23) [.gitmodules1-4](../.gitmodules#L1-L4)

---

## Command Line Interface Structure

After building, moss provides a hierarchical command structure through the `MossCLI` root command:

```mermaid
flowchart TD

MAIN["main.d<br>Program Entry"]
CLI["MossCLI struct<br>Root Command"]
INSTALL["InstallCommand<br>moss install"]
REMOVE["RemoveCommand<br>moss remove"]
SEARCH["SearchCommand<br>moss search"]
INFO["InfoCommand<br>moss info"]
LIST["ListCommand<br>moss list"]
REMOTE["RemoteCommand<br>moss remote"]
INSPECT["InspectCommand<br>moss inspect"]
LISTAVAIL["ListAvailableCommand<br>moss list available"]
LISTINST["ListInstalledCommand<br>moss list installed"]
REMOTEADD["RemoteAddCommand<br>moss remote add"]
REMOTELIST["RemoteListCommand<br>moss remote list"]
REMOTEUPDATE["RemoteUpdateCommand<br>moss remote update"]
REMOTEREMOVE["RemoteRemoveCommand<br>moss remote remove"]

MAIN --> CLI
CLI --> INSTALL
CLI --> REMOVE
CLI --> SEARCH
CLI --> INFO
CLI --> LIST
CLI --> REMOTE
CLI --> INSPECT
LIST --> LISTAVAIL
LIST --> LISTINST
REMOTE --> REMOTEADD
REMOTE --> REMOTELIST
REMOTE --> REMOTEUPDATE
REMOTE --> REMOTEREMOVE
```

**Diagram: CLI Command Hierarchy**

The `MossCLI.construct()` method registers all commands using `cliProcessor` and `addCommand` [source/moss/client/cli/package.d71-89](../source/moss/client/cli/package.d#L71-L89) Each command is implemented as a D struct with the `@CommandName`, `@CommandUsage`, and `@CommandHelp` attributes.

**Global Options:**

| Option | Short | Description | Default |
| --- | --- | --- | --- |
| `--debug` | `-d` | Enable trace logging | `false` |
| `--directory` | `-D` | Set root directory | `"/"` |
| `--yes-all` | `-y` | Skip confirmation prompts | `false` |

These options are defined on the `MossCLI` struct [source/moss/client/cli/package.d94-107](../source/moss/client/cli/package.d#L94-L107) and inherited by all subcommands.

**Sources:** [source/moss/client/cli/package.d58-109](../source/moss/client/cli/package.d#L58-L109) [source/moss/client/cli/install.d36-38](../source/moss/client/cli/install.d#L36-L38)

---

## Basic Command Workflow

Most commands follow this initialization pattern:

```mermaid
sequenceDiagram
  participant User
  participant Command Struct
  participant (e.g., InstallCommand)
  participant MossCLI
  participant Root Command
  participant initialiseClient()
  participant MossClient
  participant System Orchestrator

  User->>Command Struct: "run() invoked"
  Command Struct->>MossCLI: "findAncestor!MossCLI()"
  Command Struct->>initialiseClient(): "initialiseClient(pt)"
  initialiseClient()->>MossCLI: "check rootCLI.debugging"
  loop [debugging enabled]
    initialiseClient()->>initialiseClient(): "globalLogLevel = LogLevel.trace"
  end
  initialiseClient()->>MossClient: "new MossClient(rootDirectory)"
  MossClient-->>Command Struct: "returns cl"
  Command Struct->>MossClient: "perform operations"
  Command Struct->>MossClient: "cl.close()"
```

**Diagram: Command Initialization Flow**

Every command struct contains a `BaseCommand pt` member and uses alias-this for inheritance [source/moss/client/cli/install.d39-40](../source/moss/client/cli/install.d#L39-L40) The `run()` method:

1. Retrieves the root `MossCLI` instance via `findAncestor` [source/moss/client/cli/install.d47](../source/moss/client/cli/install.d#L47-L47)
2. Calls `initialiseClient()` to create a `MossClient` [source/moss/client/cli/install.d48](../source/moss/client/cli/install.d#L48-L48)
3. Configures logging based on `--debug` flag [source/moss/client/cli/package.d44-47](../source/moss/client/cli/package.d#L44-L47)
4. Performs command-specific operations
5. Ensures cleanup with `scope(exit) cl.close()` [source/moss/client/cli/install.d49-52](../source/moss/client/cli/install.d#L49-L52)

**Sources:** [source/moss/client/cli/package.d37-53](../source/moss/client/cli/package.d#L37-L53) [source/moss/client/cli/install.d45-52](../source/moss/client/cli/install.d#L45-L52)

---

## Example: Installing a Package

The install command demonstrates moss's typical workflow:

```mermaid
sequenceDiagram
  participant User
  participant InstallCommand.run()
  participant MossClient
  participant cl.registry
  participant cl.ui

  User->>InstallCommand.run(): "moss install nano"
  loop [Package is .stone file]
    InstallCommand.run()->>MossClient: "cl.cobbler.loadPackage()"
    MossClient-->>InstallCommand.run(): "RegistryItem"
    InstallCommand.run()->>cl.registry: "byProvider(search.type, search.target)"
    cl.registry-->>InstallCommand.run(): "candidates"
    InstallCommand.run()->>InstallCommand.run(): "select candidates.front"
    InstallCommand.run()->>cl.registry: "tx = transaction()"
    InstallCommand.run()->>cl.registry: "tx.installPackages(selections)"
    InstallCommand.run()->>cl.registry: "tx.apply()"
    cl.registry-->>InstallCommand.run(): "problems list"
    InstallCommand.run()->>cl.ui: "ui.warn(problems)"
    InstallCommand.run()-->>User: "return 1"
    InstallCommand.run()->>cl.ui: "ui.inform(package list)"
    InstallCommand.run()->>cl.ui: "ui.emitAsColumns(newPkgs)"
    InstallCommand.run()->>cl.ui: "ui.ask('Continue?')"
    cl.ui-->>User: "prompt"
    User-->>cl.ui: "yes/no"
    InstallCommand.run()->>cl.ui: "ui.warn('Exiting')"
    InstallCommand.run()-->>User: "return 1"
  end
  InstallCommand.run()->>MossClient: "cl.applyTransaction(tx)"
  MossClient-->>InstallCommand.run(): "success"
  InstallCommand.run()-->>User: "return 0"
```

**Diagram: Install Command Flow**

The implementation handles both package names and local `.stone` files [source/moss/client/cli/install.d57-73](../source/moss/client/cli/install.d#L57-L73) Package name resolution uses `fromString!Provider()` and `byProvider()` to find candidates [source/moss/client/cli/install.d74-83](../source/moss/client/cli/install.d#L74-L83) Transaction creation and application follows the pattern:

1. Create transaction: `cl.registry.transaction()` [source/moss/client/cli/install.d85](../source/moss/client/cli/install.d#L85-L85)
2. Add packages: `tx.installPackages(selections)` [source/moss/client/cli/install.d86](../source/moss/client/cli/install.d#L86-L86)
3. Resolve dependencies: `tx.apply()` [source/moss/client/cli/install.d87](../source/moss/client/cli/install.d#L87-L87)
4. Check for problems: `tx.problems()` [source/moss/client/cli/install.d88-99](../source/moss/client/cli/install.d#L88-L99)
5. Display preview and confirm [source/moss/client/cli/install.d100-124](../source/moss/client/cli/install.d#L100-L124)
6. Execute: `cl.applyTransaction(tx)` [source/moss/client/cli/install.d126](../source/moss/client/cli/install.d#L126-L126)

**Sources:** [source/moss/client/cli/install.d45-129](../source/moss/client/cli/install.d#L45-L129)

---

## Inspecting Packages

The inspect command examines `.stone` package files, manifest files, or index files without installation:

```
# Inspect a .stone package
moss inspect package-1.0-1-x86_64.stone

# Inspect a manifest file
moss inspect manifest.x86_64.bin

# Inspect a repository index
moss inspect stone.index
```

The command accepts files with `.stone`, `manifest.x86_64.bin`, or `stone.index` extensions [source/moss/client/cli/inspect.d68-72](../source/moss/client/cli/inspect.d#L68-L72) It uses the `Reader` class from `moss.format.binary.reader` to parse the binary format [source/moss/client/cli/inspect.d94](../source/moss/client/cli/inspect.d#L94-L94) and displays information about each payload type:

| Payload Type | Information Displayed |
| --- | --- |
| `PayloadType.Meta` | Package metadata (name, version, dependencies, providers) |
| `PayloadType.Layout` | File layout (paths, types, hashes) |
| `PayloadType.Index` | Asset index (hashes, sizes) |

For each payload, the command shows compression statistics, record counts, and payload-specific content [source/moss/client/cli/inspect.d101-126](../source/moss/client/cli/inspect.d#L101-L126)

**Sources:** [source/moss/client/cli/inspect.d40-220](../source/moss/client/cli/inspect.d#L40-L220)

---

## Next Steps

After successfully building and testing moss, you can:

* **Learn the full command set**: See [CLI Commands](4-cli-commands) for detailed documentation
* **Understand the architecture**: See [Architecture](3-architecture) to learn how moss works internally
* **Configure repositories**: See [Remote Repository Management](4.4-remote-repository-management) to add package sources
* **Study the transaction system**: See [Transaction System](5.2-transaction-system) to understand dependency resolution
* **Explore the database layer**: See [Database Layer](3.4-database-layer) to understand state and metadata storage

The most common next step is adding remote repositories to access packages:

```
# Add a repository
moss remote add volatile https://dev.serpentos.com/volatile

# Update repository indices
moss remote update

# Search for packages
moss search <term>

# Install packages
moss install <package>
```

**Sources:** [source/moss/client/cli/package.d58-109](../source/moss/client/cli/package.d#L58-L109)