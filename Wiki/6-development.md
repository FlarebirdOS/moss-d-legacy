# Development

Relevant source files

* [.gitmodules](../.gitmodules)
* [dub.json](../dub.json)
* [meson.build](../meson.build)
* [source/moss/client/cli/inspect.d](../source/moss/client/cli/inspect.d)
* [source/moss/client/package.d](../source/moss/client/package.d)

This page provides technical guidance for developers working on the moss-d-legacy codebase. It covers the build system configuration, dependency architecture, module organization, and development workflows. For instructions on building and running moss as an end user, see [Getting Started](2-getting-started). For detailed architecture of runtime components, see [Architecture](3-architecture).

## Build System Architecture

moss-d-legacy employs a dual build system strategy to support both development and production scenarios. The [dub.json1-22](../dub.json#L1-L22) configuration manages D language dependencies and development builds, while [meson.build1-100](../meson.build#L1-L100) orchestrates production builds with optimized linking and integration with the libmoss subproject.

```mermaid
flowchart TD

DUB["dub.json<br>Development Build"]
MESON["meson.build<br>Production Build"]
LDC["LDC Compiler<br>version >= 1.31.0"]
LIBMOSS_CONFIG["libmoss_config<br>Configuration System"]
LIBMOSS_CORE["libmoss_core<br>Core Utilities"]
LIBMOSS_DB["libmoss_db<br>Database Abstraction"]
LIBMOSS_DEPS["libmoss_deps<br>Dependency Resolution"]
LIBMOSS_FORMAT["libmoss_format_binary<br>Binary Format Parser"]
LIBMOSS_FETCHER["libmoss_fetcher<br>Download Manager"]
SERPSTYLE["serpent-style<br>Git Submodule"]
MOSS_SOURCES["25 .d source files<br>moss/client/**"]
MAIN["main.d<br>Entry Point"]
MOSS_EXE["bin/moss<br>Executable"]

DUB --> LDC
DUB --> LIBMOSS_CONFIG
DUB --> SERPSTYLE
MESON --> LDC
MESON --> LIBMOSS_CONFIG
MESON --> LIBMOSS_CORE
MESON --> LIBMOSS_DB
MESON --> LIBMOSS_DEPS
MESON --> LIBMOSS_FORMAT
MESON --> LIBMOSS_FETCHER
MESON --> MOSS_SOURCES
MESON --> MAIN
LIBMOSS_CONFIG --> MOSS_EXE
LIBMOSS_CORE --> MOSS_EXE
LIBMOSS_DB --> MOSS_EXE
LIBMOSS_DEPS --> MOSS_EXE
LIBMOSS_FORMAT --> MOSS_EXE
LIBMOSS_FETCHER --> MOSS_EXE
MOSS_SOURCES --> MOSS_EXE
MAIN --> MOSS_EXE

subgraph subGraph5 ["Build Output"]
    MOSS_EXE
end

subgraph subGraph4 ["Source Files"]
    MOSS_SOURCES
    MAIN
end

subgraph subGraph3 ["External Dependencies"]
    SERPSTYLE
end

subgraph subGraph2 ["libmoss Subproject"]
    LIBMOSS_CONFIG
    LIBMOSS_CORE
    LIBMOSS_DB
    LIBMOSS_DEPS
    LIBMOSS_FORMAT
    LIBMOSS_FETCHER
end

subgraph subGraph1 ["Compiler Requirements"]
    LDC
end

subgraph subGraph0 ["Build Configuration"]
    DUB
    MESON
end
```

**Sources:** [dub.json1-22](../dub.json#L1-L22) [meson.build1-100](../meson.build#L1-L100) [.gitmodules1-3](../.gitmodules#L1-L3)

### DUB Configuration

The [dub.json1-22](../dub.json#L1-L22) file defines the project metadata and development dependencies:

| Field | Value | Purpose |
| --- | --- | --- |
| `name` | "moss" | Package identifier |
| `version` | "1.0.1" | Semantic version |
| `targetPath` | "bin" | Output directory for executable |
| `toolchainRequirements.ldc` | ">=1.31.0" | Minimum compiler version |
| `dependencies.libmoss.path` | "../libmoss" | Local path dependency |
| `stringImportPaths` | ["data"] | Compile-time import directory |

The DUB configuration enables rapid development iteration by managing D dependencies declaratively. The path dependency on libmoss at [dub.json18-20](../dub.json#L18-L20) allows developers to work on both repositories simultaneously without complex build coordination.

**Sources:** [dub.json1-22](../dub.json#L1-L22)

### Meson Build System

The [meson.build1-100](../meson.build#L1-L100) file provides production-grade build orchestration with several key features:

**Compiler Validation**: [meson.build10-13](../meson.build#L10-L13) enforces the LDC version requirement, failing the build if an incompatible compiler is detected.

**Subproject Integration**: [meson.build16-22](../meson.build#L16-L22) declares libmoss as a Meson subproject with specific configuration:

* `default_library=static`: Forces static linking for portability
* `with-format=binary`: Enables only binary format support (excludes recipe format)
* `version: '>=1.2.0'`: Ensures API compatibility

**Dependency Extraction**: [meson.build25-40](../meson.build#L25-L40) retrieves six separate link targets from the libmoss subproject:

```mermaid
flowchart TD

LIBMOSS_SUBPROJECT["libmoss subproject"]
CONFIG["link_libmoss_config"]
CORE["link_libmoss_core"]
DB["link_libmoss_db"]
DEPS["link_libmoss_deps"]
FETCHER["link_libmoss_fetcher"]
FORMAT["link_libmoss_format_binary"]
MOSS_EXECUTABLE["moss executable"]

LIBMOSS_SUBPROJECT --> CONFIG
LIBMOSS_SUBPROJECT --> CORE
LIBMOSS_SUBPROJECT --> DB
LIBMOSS_SUBPROJECT --> DEPS
LIBMOSS_SUBPROJECT --> FETCHER
LIBMOSS_SUBPROJECT --> FORMAT
CONFIG --> MOSS_EXECUTABLE
CORE --> MOSS_EXECUTABLE
DB --> MOSS_EXECUTABLE
DEPS --> MOSS_EXECUTABLE
FETCHER --> MOSS_EXECUTABLE
FORMAT --> MOSS_EXECUTABLE
```

**Static Linking**: [meson.build98](../meson.build#L98-L98) specifies `--link-defaultlib-shared=false` to statically link the D runtime and standard library, reducing runtime dependencies and ensuring moss operates in minimal environments.

**Sources:** [meson.build1-100](../meson.build#L1-L100)

## Source File Organization

The moss codebase organizes 25 D source files into a hierarchical module structure. The [meson.build42-76](../meson.build#L42-L76) file enumerates all source files, revealing the architectural organization:

```mermaid
flowchart TD

UI["client/ui.d"]
RENDERER["client/renderer.d"]
PROGRESSBAR["client/progressbar.d"]
LABEL["client/label.d"]
REMOTES["client/remotes.d"]
SYSTEMCACHE["client/systemcache.d"]
SYSTEMROOT["client/systemroot.d"]
ACTIVEPLUGIN["client/activeplugin.d"]
REMOTEPLUGIN["client/remoteplugin.d"]
COBBLEPLUGIN["client/cobbleplugin.d"]
INSTALLDB["client/installdb.d"]
LAYOUTDB["client/layoutdb.d"]
METADB["client/metadb.d"]
STATEDB["client/statedb.d"]
MAIN["source/main.d"]
CLI_PACKAGE["cli/package.d"]
CLI_INDEX["cli/index.d"]
CLI_INFO["cli/info.d"]
CLI_INSPECT["cli/inspect.d"]
CLI_INSTALL["cli/install.d"]
CLI_LIST["cli/list.d"]
CLI_LIST_AVAIL["cli/list_available.d"]
CLI_LIST_INST["cli/list_installed.d"]
CLI_REMOVE["cli/remove.d"]
CLI_SEARCH["cli/search.d"]
CLI_REMOTE["cli/remote.d"]
CLI_REMOTE_ADD["cli/remote_add.d"]
CLI_REMOTE_LIST["cli/remote_list.d"]
CLI_REMOTE_UPDATE["cli/remote_update.d"]
CLI_REMOTE_REMOVE["cli/remote_remove.d"]
CLIENT_PACKAGE["client/package.d"]
CLIENT_IMPL["client/impl.d"]
CLIENT_INSTALLATION["client/installation.d"]

MAIN --> CLIENT_PACKAGE
CLI_PACKAGE --> CLIENT_PACKAGE

subgraph subGraph2 ["moss.client (Core Implementation)"]
    CLIENT_PACKAGE
    CLIENT_IMPL
    CLIENT_INSTALLATION
end

subgraph subGraph1 ["moss.client.cli (Commands)"]
    CLI_PACKAGE
    CLI_INDEX
    CLI_INFO
    CLI_INSPECT
    CLI_INSTALL
    CLI_LIST
    CLI_LIST_AVAIL
    CLI_LIST_INST
    CLI_REMOVE
    CLI_SEARCH
    CLI_REMOTE
    CLI_REMOTE_ADD
    CLI_REMOTE_LIST
    CLI_REMOTE_UPDATE
    CLI_REMOTE_REMOVE
end

subgraph subGraph0 ["Entry Point"]
    MAIN
end

subgraph subGraph6 ["moss.client (UI)"]
    UI
    RENDERER
    PROGRESSBAR
    LABEL
end

subgraph subGraph5 ["moss.client (Management)"]
    REMOTES
    SYSTEMCACHE
    SYSTEMROOT
end

subgraph subGraph4 ["moss.client (Plugins)"]
    ACTIVEPLUGIN
    REMOTEPLUGIN
    COBBLEPLUGIN
end

subgraph subGraph3 ["moss.client (Databases)"]
    INSTALLDB
    LAYOUTDB
    METADB
    STATEDB
end
```

**Sources:** [meson.build42-76](../meson.build#L42-L76)

### Module Facade Pattern

The [source/moss/client/package.d1-20](../source/moss/client/package.d#L1-L20) implements the module facade pattern, which consolidates the public API through selective re-exports:

| Line Range | Purpose |
| --- | --- |
| [16](../16) | Declares module `moss.client` |
| [18](../18) | Re-exports `moss.client.impl` |
| [19](../19) | Re-exports `moss.client.installation` |

This pattern allows external consumers to import the entire client API with a single `import moss.client;` statement, abstracting the internal organization. The facade exposes only `impl` and `installation` modules, while keeping implementation details (databases, plugins, UI components) as internal modules.

**Sources:** [source/moss/client/package.d1-20](../source/moss/client/package.d#L1-L20)

### Command Module Structure

Command modules follow a consistent pattern demonstrated in [source/moss/client/cli/inspect.d1-220](../source/moss/client/cli/inspect.d#L1-L220) Each command module contains:

**Module Documentation**: [source/moss/client/cli/inspect.d7-16](../source/moss/client/cli/inspect.d#L7-L16) provides module-level documentation including purpose, safety notes, authors, and license.

**Command Struct**: [source/moss/client/cli/inspect.d40-76](../source/moss/client/cli/inspect.d#L40-L76) defines the command as a struct with UDA (User Defined Attributes) annotations:

```
@CommandName("inspect")
@CommandHelp("Inspect contents of a moss archive...")
@CommandUsage("[.stone|manifest.*.bin|stone.index]")
struct InspectCommand
```

**BaseCommand Integration**: [source/moss/client/cli/inspect.d52-53](../source/moss/client/cli/inspect.d#L52-L53) embeds `BaseCommand` using alias this:

```
BaseCommand pt;
alias pt this;
```

This provides access to shared command infrastructure including logging, directory management, and user interface components.

**Entry Point**: [source/moss/client/cli/inspect.d58-75](../source/moss/client/cli/inspect.d#L58-L75) marks the `run` method with `@CommandEntry()` to designate it as the command's execution entry point.

**Sources:** [source/moss/client/cli/inspect.d1-220](../source/moss/client/cli/inspect.d#L1-L220)

## Development Workflow

### Building for Development

The DUB build system supports rapid iteration:

```
# Build with DUB (development)
dub build

# Run with arguments
dub run -- install <package>

# Clean build artifacts
dub clean
```

The [dub.json11-13](../dub.json#L11-L13) configuration enables compile-time string imports from the `data/` directory, allowing development of data-driven features.

### Building for Production

The Meson build system produces optimized binaries:

```
# Configure build
meson setup build --buildtype=release

# Compile
meson compile -C build

# Install system-wide
sudo meson install -C build
```

The [meson.build91-99](../meson.build#L91-L99) executable definition specifies installation to the system binary directory.

**Sources:** [dub.json1-22](../dub.json#L1-L22) [meson.build91-99](../meson.build#L91-L99)

### Dependency Management

The libmoss dependency structure requires coordinated development:

```mermaid
flowchart TD

MOSS_REPO["moss-d-legacy repository"]
LIBMOSS_REPO["libmoss repository"]
MOSS_DUB["dub.json<br>path: ../libmoss"]
MOSS_MESON["meson.build<br>subproject libmoss"]
SERPENT_STYLE["serpent-style<br>Git Submodule"]

MOSS_REPO --> MOSS_DUB
MOSS_REPO --> MOSS_MESON
MOSS_DUB --> LIBMOSS_REPO
MOSS_MESON --> LIBMOSS_REPO
MOSS_REPO --> SERPENT_STYLE
```

**Development Mode**: The [dub.json18-20](../dub.json#L18-L20) path dependency assumes libmoss is checked out adjacent to moss-d-legacy:

```
parent-directory/
├── moss-d-legacy/
└── libmoss/
```

**Production Mode**: Meson uses wrap files to fetch libmoss dependencies automatically during build configuration.

**Git Submodules**: The [.gitmodules1-3](../.gitmodules#L1-L3) configuration declares serpent-style as a submodule, which must be initialized:

```
git submodule update --init --recursive
```

**Sources:** [dub.json18-20](../dub.json#L18-L20) [.gitmodules1-3](../.gitmodules#L1-L3)

### Testing Command Implementations

Command modules can be tested in isolation by invoking specific functionality:

```
# Inspect a local .stone file
./bin/moss inspect /path/to/package.stone

# Test with debug logging
./bin/moss --debug inspect package.stone
```

The [source/moss/client/cli/inspect.d58-75](../source/moss/client/cli/inspect.d#L58-L75) entry point demonstrates command argument handling, where `argv` contains positional arguments after the command name.

**Sources:** [source/moss/client/cli/inspect.d58-75](../source/moss/client/cli/inspect.d#L58-L75)

## Code Style and Conventions

### Module Safety Annotations

The codebase uses D's safety system selectively. Note the comment at [source/moss/client/cli/inspect.d12](../source/moss/client/cli/inspect.d#L12-L12):

```
* FIXME: Needs to be converted to @safe !
```

Some modules mark sections as `@trusted` ([source/moss/client/cli/inspect.d78](../source/moss/client/cli/inspect.d#L78-L78)) when interfacing with unsafe operations like file I/O, while the entry point may be `@safe` ([source/moss/client/cli/inspect.d58](../source/moss/client/cli/inspect.d#L58-L58)).

### Import Organization

The inspect command demonstrates standard import patterns at [source/moss/client/cli/inspect.d20-35](../source/moss/client/cli/inspect.d#L20-L35):

1. Public re-exports: `public import moss.core.cli;`
2. Internal moss modules: `moss.client.ui`, `moss.core`, etc.
3. Standard library: `std.algorithm`, `std.file`, etc.

**Sources:** [source/moss/client/cli/inspect.d12-35](../source/moss/client/cli/inspect.d#L12-L35)

### Error Handling

Commands use multiple error reporting mechanisms:

* Standard logger: `error()`, `info()`, etc.
* Direct stderr output: `stderr.writefln`
* Return codes: Non-zero for errors, zero for success

The [source/moss/client/cli/inspect.d60-64](../source/moss/client/cli/inspect.d#L60-L64) demonstrates argument validation with early return on error.

**Sources:** [source/moss/client/cli/inspect.d60-64](../source/moss/client/cli/inspect.d#L60-L64)

## Summary

The moss-d-legacy development environment provides:

* **Dual Build Systems**: DUB for development iteration, Meson for production deployment
* **Modular Architecture**: Six separate libmoss libraries linked statically
* **Organized Source Tree**: Clear separation between commands, core logic, databases, plugins, and UI
* **Facade Pattern**: Public API consolidation through module re-exports
* **Command Framework**: UDA-based command registration with BaseCommand integration

For build instructions, see [Building moss](2.1-building-moss). For module details, see [Module Structure](6.2-module-structure). For understanding the runtime architecture, see [Architecture](3-architecture).

**Sources:** [dub.json1-22](../dub.json#L1-L22) [meson.build1-100](../meson.build#L1-L100) [source/moss/client/package.d1-20](../source/moss/client/package.d#L1-L20) [source/moss/client/cli/inspect.d1-220](../source/moss/client/cli/inspect.d#L1-L220)