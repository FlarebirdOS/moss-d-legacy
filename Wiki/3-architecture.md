# Architecture

Relevant source files

* [source/moss/client/cobbleplugin.d](../source/moss/client/cobbleplugin.d)
* [source/moss/client/impl.d](../source/moss/client/impl.d)
* [source/moss/client/installation.d](../source/moss/client/installation.d)
* [source/moss/client/installdb.d](../source/moss/client/installdb.d)
* [source/moss/client/metadb.d](../source/moss/client/metadb.d)
* [source/moss/client/package.d](../source/moss/client/package.d)
* [source/moss/client/remoteplugin.d](../source/moss/client/remoteplugin.d)
* [source/moss/client/statedb.d](../source/moss/client/statedb.d)

This page provides a comprehensive overview of moss's architecture, explaining the layered design and how components interact to deliver package management functionality. The architecture is organized into distinct layers with clear separation of concerns and unidirectional dependency flow.

For detailed information about specific subsystems:

* System components and initialization: [System Overview](3.1-system-overview)
* Central orchestration logic: [MossClient Orchestration](3.2-mossclient-orchestration)
* Plugin system for package sources: [Plugin Architecture](3.3-plugin-architecture)
* Database components: [Database Layer](3.4-database-layer)
* Content-addressable storage: [Storage and Caching](3.5-storage-and-caching)

For command-line interface details, see [CLI Commands](4-cli-commands).

## Layered Architecture

moss follows a strict layered architecture where higher layers depend on lower layers but not vice versa. This design ensures modularity, testability, and clear separation of concerns.

### Layer Overview

```mermaid
flowchart TD

MAIN["main()<br>Logging setup"]
MOSSCLI["MossCLI<br>Command router"]
INSTALLCMD["InstallCommand"]
REMOVECMD["RemoveCommand"]
SEARCHCMD["SearchCommand"]
INFOCMD["InfoCommand"]
LISTCMD["ListCommand"]
REMOTECMD["RemoteCommand"]
INSPECTCMD["InspectCommand"]
MOSSCLIENT["MossClient<br>applyTransaction()<br>cachePackage()"]
INSTALLATION["Installation<br>joinPath()<br>stagingPath()"]
REGISTRY["RegistryManager<br>transaction()<br>byProvider()"]
REMOTEMGR["RemoteManager<br>add()<br>refresh()"]
FETCHCTRL["FetchController<br>enqueue()<br>fetch()"]
REGPLUGIN["RegistryPlugin<br>interface"]
ACTIVE["ActivePlugin"]
REMOTE["RemotePlugin"]
COBBLE["CobblePlugin"]
STATEDB["StateDB<br>createState()<br>save()"]
INSTALLDB["InstallDB<br>install()"]
LAYOUTDB["LayoutDB<br>entries()"]
METADB["MetaDB<br>byID()<br>byProvider()"]
SYSCACHE["SystemCache<br>install()<br>fullPath()"]
SYSROOT["SystemRoot<br>pushEntries()<br>apply()"]

MOSSCLI --> INSTALLCMD
MOSSCLI --> REMOVECMD
MOSSCLI --> SEARCHCMD
MOSSCLI --> INFOCMD
MOSSCLI --> LISTCMD
MOSSCLI --> REMOTECMD
MOSSCLI --> INSPECTCMD
INSTALLCMD --> MOSSCLIENT
REMOVECMD --> MOSSCLIENT
SEARCHCMD --> MOSSCLIENT
MOSSCLIENT --> REGISTRY
MOSSCLIENT --> REMOTEMGR
MOSSCLIENT --> FETCHCTRL
MOSSCLIENT --> STATEDB
MOSSCLIENT --> SYSCACHE
REGISTRY --> REGPLUGIN
ACTIVE --> INSTALLDB
ACTIVE --> STATEDB
REMOTE --> METADB
COBBLE --> METADB
MOSSCLIENT --> SYSROOT

subgraph Storage ["Storage Layer"]
    SYSCACHE
    SYSROOT
    SYSROOT --> SYSCACHE
end

subgraph Databases ["Database Layer"]
    STATEDB
    INSTALLDB
    LAYOUTDB
    METADB
    INSTALLDB --> METADB
end

subgraph Plugins ["Plugin Architecture"]
    REGPLUGIN
    ACTIVE
    REMOTE
    COBBLE
    REGPLUGIN --> ACTIVE
    REGPLUGIN --> REMOTE
    REGPLUGIN --> COBBLE
end

subgraph PkgMgmt ["Package Management Layer"]
    REGISTRY
    REMOTEMGR
    FETCHCTRL
end

subgraph Orchestration ["Client Orchestration Layer"]
    MOSSCLIENT
    INSTALLATION
    MOSSCLIENT --> INSTALLATION
end

subgraph Commands ["Command Layer"]
    INSTALLCMD
    REMOVECMD
    SEARCHCMD
    INFOCMD
    LISTCMD
    REMOTECMD
    INSPECTCMD
end

subgraph Entry ["Entry Point Layer"]
    MAIN
    MOSSCLI
    MAIN --> MOSSCLI
end
```

**Sources:** [source/moss/client/impl.d103-619](../source/moss/client/impl.d#L103-L619) [source/moss/client/installation.d47-228](../source/moss/client/installation.d#L47-L228) [source/moss/client/package.d16-20](../source/moss/client/package.d#L16-L20)

### Layer Responsibilities

| Layer | Primary Components | Responsibility |
| --- | --- | --- |
| Entry Point | `main`, `MossCLI` | Parse arguments, route to commands |
| Command | `*Command` classes | Implement user-facing operations |
| Client Orchestration | `MossClient`, `Installation` | Coordinate subsystems, manage transactions |
| Package Management | `RegistryManager`, `RemoteManager`, `FetchController` | Resolve dependencies, manage repositories, download packages |
| Plugin Architecture | `RegistryPlugin` implementations | Provide uniform interface to package sources |
| Database | `StateDB`, `InstallDB`, `LayoutDB`, `MetaDB` | Persist state, package metadata, layouts |
| Storage | `SystemCache`, `SystemRoot` | Store assets, construct filesystem trees |

**Sources:** [source/moss/client/impl.d103-159](../source/moss/client/impl.d#L103-L159) [source/moss/client/metadb.d145-481](../source/moss/client/metadb.d#L145-L481) [source/moss/client/statedb.d93-208](../source/moss/client/statedb.d#L93-L208)

## Component Initialization

The `MossClient` constructor [source/moss/client/impl.d108-158](../source/moss/client/impl.d#L108-L158) orchestrates the initialization of all subsystems in a specific order to establish dependencies correctly.

### MossClient Initialization Sequence

```mermaid
sequenceDiagram
  participant Constructor
  participant FetchController
  participant UserInterface
  participant Installation
  participant RegistryManager
  participant InstallDB
  participant SystemCache
  participant RemoteManager
  participant StateDB
  participant LayoutDB
  participant ActivePlugin
  participant CobblePlugin

  Constructor->>FetchController: new FetchController(4 workers)
  Constructor->>UserInterface: new UserInterface()
  Constructor->>Installation: new Installation(root)
  Constructor->>Installation: ensureDirectories()
  Constructor->>RegistryManager: new RegistryManager()
  Constructor->>InstallDB: new InstallDB(installation)
  Constructor->>InstallDB: connect()
  Constructor->>SystemCache: new SystemCache(installation)
  Constructor->>SystemCache: connect()
  Constructor->>RemoteManager: new RemoteManager(registry, fc, installation)
  Constructor->>StateDB: new StateDB(installation)
  Constructor->>StateDB: connect()
  Constructor->>LayoutDB: new LayoutDB(installation)
  Constructor->>LayoutDB: connect()
  Constructor->>ActivePlugin: new ActivePlugin(installation, installDB, stateDB)
  Constructor->>RegistryManager: addPlugin(active)
  Constructor->>CobblePlugin: new CobblePlugin(installation)
  Constructor->>RegistryManager: addPlugin(cobble)
  Constructor->>Constructor: Setup progress bars
  Constructor->>Constructor: Setup fetch callbacks
```

**Sources:** [source/moss/client/impl.d108-158](../source/moss/client/impl.d#L108-L158)

### Key Initialization Steps

1. **FetchController** (4 workers): [source/moss/client/impl.d111](../source/moss/client/impl.d#L111-L111)

   * Manages parallel downloads with 4 worker threads
   * Provides `fetchContext` property for enqueueing downloads
2. **Installation**: [source/moss/client/impl.d113-114](../source/moss/client/impl.d#L113-L114)

   * Detects root directory and mutability (read-only vs read-write)
   * Creates required directories: `/.moss/db`, `/.moss/cache`, `/.moss/remotes`, `/.moss/root/staging`
3. **Database Connections**: [source/moss/client/impl.d118-134](../source/moss/client/impl.d#L118-L134)

   * Opens connections to persistent storage
   * Uses LMDB backend for all databases
   * Creates database models if in read-write mode
4. **Plugin Registration**: [source/moss/client/impl.d137-142](../source/moss/client/impl.d#L137-L142)

   * `ActivePlugin` for installed packages
   * `CobblePlugin` for local .stone files
   * Remote plugins added dynamically via `RemoteManager`
5. **Callback Setup**: [source/moss/client/impl.d155-157](../source/moss/client/impl.d#L155-L157)

   * `onComplete`: Triggers package caching
   * `onFail`: Handles download failures
   * `onProgress`: Updates progress bars

**Sources:** [source/moss/client/impl.d103-158](../source/moss/client/impl.d#L103-L158) [source/moss/client/installation.d59-129](../source/moss/client/installation.d#L59-L129)

## Filesystem Layout

moss maintains a well-defined directory structure within the installation root (typically `/`).

### Directory Structure

```mermaid
flowchart TD

ROOT["/  <br>(Installation root)"]
MOSS["/.moss/"]
USR["/usr  <br>(Active system)"]
DB["/.moss/db/<br>State databases"]
CACHE["/.moss/cache/<br>Downloaded packages"]
REMOTES["/.moss/remotes/<br>Repository indices"]
ROOTDIR["/.moss/root/"]
ASSETS["/.moss/assets/<br>Content-addressed storage"]
STAGING["/.moss/root/staging/<br>Transaction assembly"]
ARCHIVED["/.moss/root/1/<br>/.moss/root/2/<br>Archived states"]
STATEDB["state  <br>(StateDB)"]
INSTALLDB["install  <br>(InstallDB)"]
LAYOUTDB["layout  <br>(LayoutDB)"]
DOWNLOADS["downloads/v1/<br>hash-prefix/"]
REMOTEDB["/db<br>(MetaDB per remote)"]
REMOTEINDEX["/stone.index"]

ROOT --> MOSS
ROOT --> USR
MOSS --> DB
MOSS --> CACHE
MOSS --> REMOTES
MOSS --> ROOTDIR
MOSS --> ASSETS
DB --> STATEDB
DB --> INSTALLDB
DB --> LAYOUTDB
CACHE --> DOWNLOADS
REMOTES --> REMOTEDB
REMOTES --> REMOTEINDEX
ROOTDIR --> STAGING
ROOTDIR --> ARCHIVED
```

**Sources:** [source/moss/client/installation.d111-213](../source/moss/client/installation.d#L111-L213)

### Path Construction Methods

The `Installation` class provides methods for constructing paths within the moss directory structure:

| Method | Example Output | Purpose |
| --- | --- | --- |
| `joinPath(...)` | `/<root>/path` | Join paths from root |
| `dbPath(...)` | `/.moss/db/state` | Database storage paths |
| `cachePath(...)` | `/.moss/cache/downloads/v1` | Downloaded package cache |
| `assetsPath(...)` | `/.moss/assets/abc12...` | Content-addressed assets |
| `rootPath(...)` | `/.moss/root/1/usr` | Archived state directories |
| `stagingPath(...)` | `/.moss/root/staging/usr` | Transaction staging area |

**Sources:** [source/moss/client/installation.d155-213](../source/moss/client/installation.d#L155-L213)

### Active State Detection

moss determines the active state ID through two methods [source/moss/client/installation.d59-86](../source/moss/client/installation.d#L59-L86):

1. **Modern Method**: Read `/usr/.stateID` file directly
2. **Legacy Method**: Parse symlink target from `/usr` (e.g., `/.moss/root/1/usr` → state ID 1)

The active state ID is used to:

* Archive the current system before applying transactions
* Track which packages are installed in the active system
* Enable rollback to previous states

**Sources:** [source/moss/client/installation.d59-86](../source/moss/client/installation.d#L59-L86)

## Plugin System

moss uses a plugin architecture to provide a uniform interface for querying packages from multiple sources. All plugins implement the `RegistryPlugin` interface, allowing `RegistryManager` to query them uniformly.

### Plugin Interface and Implementations

```mermaid
classDiagram
    class RegistryPlugin {
        «interface»
        +queryProviders(type, matcher, flags)
        +queryID(pkgID)
        +dependencies(pkgID)
        +providers(pkgID)
        +list(flags)
        +fetchItem(pkgID)
        +info(pkgID)
        +priority()
        +close()
    }
    class ActivePlugin {
        -Installation installation
        -InstallDB installDB
        -StateDB stateDB
        +queryProviders() : ItemFlags.Installed
        +list() : Installed packages
        +fetchItem() null(already installed)
    }
    class RemotePlugin {
        -Repository remoteConfig
        -MetaDB db
        -string dbPath
        +loadFromIndex(indexFile)
        +queryProviders() : ItemFlags.Available
        +fetchItem() : Job with remote URI
        +priority() : remoteConfig.priority
    }
    class CobblePlugin {
        -MetaDB db(temporary)
        -string dbPath(temp dir)
        +loadPackage(filename) : CobbleResult
        +queryProviders() : ItemFlags.Available
        +priority() : uint64_t.max
        +close() : Cleanup temp directory
    }
    class InstallDB {
    }
    class StateDB {
    }
    class MetaDB {
    }
    RegistryPlugin <|.. ActivePlugin
    RegistryPlugin <|.. RemotePlugin
    RegistryPlugin <|.. CobblePlugin
    ActivePlugin --> InstallDB
    ActivePlugin --> StateDB
    RemotePlugin --> MetaDB
    CobblePlugin --> MetaDB
```

**Sources:** [source/moss/client/remoteplugin.d35-182](../source/moss/client/remoteplugin.d#L35-L182) [source/moss/client/cobbleplugin.d56-222](../source/moss/client/cobbleplugin.d#L56-L222)

### Plugin Characteristics

**ActivePlugin** [source/moss/client/activeplugin.d](../source/moss/client/activeplugin.d):

* Returns packages with `ItemFlags.Installed`
* Queries `InstallDB` for package metadata
* Queries `StateDB` for active selections
* Returns `null` from `fetchItem()` (packages already on disk)
* Used during dependency resolution to understand current system state

**RemotePlugin** [source/moss/client/remoteplugin.d35-182](../source/moss/client/remoteplugin.d#L35-L182):

* Returns packages with `ItemFlags.Available`
* One instance per configured remote repository
* Maintains persistent `MetaDB` at `/.moss/remotes/<remote-id>/db`
* Loads package metadata from `stone.index` files
* Priority configurable per repository for conflict resolution
* `fetchItem()` returns `Job` with download URI and expected hash

**CobblePlugin** [source/moss/client/cobbleplugin.d56-222](../source/moss/client/cobbleplugin.d#L56-L222):

* Returns packages with `ItemFlags.Available`
* Creates temporary `MetaDB` in `/tmp/moss-cobble-XXXXXX`
* Loads local `.stone` files on-demand via `loadPackage()`
* Highest priority (`uint64_t.max`) to prefer local files
* Temporary database cleaned up on close
* `fetchItem()` returns `Job` with `file://` URI

**Sources:** [source/moss/client/remoteplugin.d35-182](../source/moss/client/remoteplugin.d#L35-L182) [source/moss/client/cobbleplugin.d56-222](../source/moss/client/cobbleplugin.d#L56-L222)

## Data Models

moss uses several data models to represent packages, states, and metadata.

### MetaEntry Model

```mermaid
classDiagram
    class MetaEntry {
        @PrimaryKey string pkgID
        string name
        string versionIdentifier
        uint64_t sourceRelease
        uint64_t buildRelease
        string architecture
        string summary
        string description
        string sourceID
        string homepage
        string[] licenses
        Dependency[] dependencies
        Provider[] providers
        string uri
        string hash
        uint64_t downloadSize
    }
    class ProviderMap {
        @PrimaryKey string identifier
        string[] pkgIDs
    }
    class State {
        @PrimaryKey @AutoIncrement StateID id
        string summary
        string description
        string[] pkgIDs
        uint64_t tsCreated
        StateType type
    }
    MetaEntry --> ProviderMap : indexed by
    State --> MetaEntry : references via pkgID
```

**Sources:** [source/moss/client/metadb.d51-132](../source/moss/client/metadb.d#L51-L132) [source/moss/client/metadb.d34-45](../source/moss/client/metadb.d#L34-L45) [source/moss/client/statedb.d55-86](../source/moss/client/statedb.d#L55-L86)

### Database Storage

All databases use LMDB as the key-value backend with ORM models defined using the `@Model` attribute:

* **MetaDB**: [source/moss/client/metadb.d145-481](../source/moss/client/metadb.d#L145-L481)

  + Stores `MetaEntry` records (package metadata)
  + Stores `ProviderMap` records (reverse lookup index)
  + Used by `InstallDB`, `RemotePlugin`, and `CobblePlugin`
* **StateDB**: [source/moss/client/statedb.d93-208](../source/moss/client/statedb.d#L93-L208)

  + Stores `State` records with auto-incrementing IDs
  + Tracks package selections per state
  + Enables rollback capability
* **InstallDB**: [source/moss/client/installdb.d25-83](../source/moss/client/installdb.d#L25-L83)

  + Wrapper around `MetaDB` for system-wide installed packages
  + Located at `/.moss/db/install`
* **LayoutDB**: Referenced but implementation not in provided files

  + Stores file layout information per package
  + Maps package IDs to filesystem entries

**Sources:** [source/moss/client/metadb.d145-229](../source/moss/client/metadb.d#L145-L229) [source/moss/client/statedb.d93-208](../source/moss/client/statedb.d#L93-L208) [source/moss/client/installdb.d25-83](../source/moss/client/installdb.d#L25-L83)

## Transaction Flow

The transaction flow demonstrates how moss processes package installation requests from command invocation through filesystem application.

### High-Level Transaction Pipeline

```mermaid
flowchart TD

CMD["Command<br>install pkg"]
TX["Create<br>Transaction"]
SEL["Select<br>Packages"]
RES["Resolve<br>Dependencies"]
CHECK["Problems?"]
PROMPT["Prompt<br>User"]
APPLY["applyTransaction()"]
END["Exit"]
STATE["Create<br>State"]
DL["Download<br>Packages"]
CACHE["Cache<br>Assets"]
SAVE["Save<br>State"]
BUILD["Build<br>Filesystem"]
FINAL["Finalize<br>Root"]
PROMOTE["Atomic<br>Swap"]
ARCHIVE["Archive<br>Old State"]

CMD --> TX
TX --> SEL
SEL --> RES
RES --> CHECK
CHECK --> PROMPT
CHECK --> APPLY
PROMPT --> APPLY
PROMPT --> END
APPLY --> STATE
STATE --> DL
DL --> CACHE
CACHE --> SAVE
SAVE --> BUILD
BUILD --> FINAL
FINAL --> PROMOTE
PROMOTE --> ARCHIVE
ARCHIVE --> END
```

**Sources:** [source/moss/client/impl.d244-401](../source/moss/client/impl.d#L244-L401)

### Transaction Application Details

The `applyTransaction()` method [source/moss/client/impl.d244-401](../source/moss/client/impl.d#L244-L401) orchestrates the complete installation pipeline:

1. **State Creation**: [source/moss/client/impl.d260](../source/moss/client/impl.d#L260-L260)

   * `stateDB.createState(tx, application)` creates new state record
   * State ID will be auto-incremented
2. **Job Queue Formation**: [source/moss/client/impl.d264-318](../source/moss/client/impl.d#L264-L318)

   * Iterates through transaction application results
   * Calls `pkg.fetch()` to get `Job` for each package
   * Skips packages already in `InstallDB`
   * Constructs download paths: `/.moss/cache/downloads/v1/<hash-prefix>/<hash>`
3. **Parallel Download**: [source/moss/client/impl.d315-318](../source/moss/client/impl.d#L315-L318)

   * Enqueues `Fetchable` items with `fetchContext.enqueue()`
   * Downloads proceed with 4 worker threads
   * Progress tracked via callbacks
4. **Caching**: [source/moss/client/impl.d552-597](../source/moss/client/impl.d#L552-L597)

   * `onComplete()` callback triggers `cachePackage()`
   * Reads package with `Reader`, extracts `MetaPayload`
   * Adds index fields: `PackageHash`, `PackageSize`, `PackageURI`
   * Installs to `SystemCache`, `LayoutDB`, and `InstallDB`
   * Updates reference counts for deduplication
5. **State Persistence**: [source/moss/client/impl.d364](../source/moss/client/impl.d#L364-L364)

   * `stateDB.save(st)` persists state to database
   * State ID now available for filesystem operations
6. **Filesystem Construction**: [source/moss/client/impl.d378-383](../source/moss/client/impl.d#L378-L383)

   * `SystemRoot` receives layout entries via `pushEntries()`
   * `apply()` constructs staging filesystem
   * Creates directories, symlinks, and hardlinks
7. **Finalization**: [source/moss/client/impl.d392-400](../source/moss/client/impl.d#L392-L400)

   * `finalizeRoot()`: Writes `os-release` and `.stateID` files
   * `updateRootLayout()`: Creates usrmerge symlinks (`/bin → /usr/bin`, etc.)
   * `promoteStagingToLive()`: Atomic swap using `renameat2(RENAME_EXCHANGE)`
   * `archiveState()`: Moves old `/usr` to `/.moss/root/<oldStateID>/usr`

**Sources:** [source/moss/client/impl.d244-526](../source/moss/client/impl.d#L244-L526)

## Atomic Operations

moss ensures system consistency through atomic filesystem operations, preventing partial or inconsistent states.

### Atomic Root Promotion

```mermaid
sequenceDiagram
  participant /.moss/root/staging/usr
  participant /usr
  participant /.moss/root/N/usr

  note over /.moss/root/staging/usr: New system built here
  note over /usr: Currently active system
  note over /.moss/root/staging/usr,/usr: promoteStagingToLive()
  /.moss/root/staging/usr->>/usr: renameat2(RENAME_EXCHANGE)
  note over /.moss/root/staging/usr,/usr: Atomic kernel operation
  note over /usr: New system now active
  note over /.moss/root/staging/usr: Old system preserved
  note over /.moss/root/staging/usr,/.moss/root/N/usr: archiveState()
  /.moss/root/staging/usr->>/.moss/root/N/usr: rename()
  note over /.moss/root/N/usr: Old system archived
```

**Sources:** [source/moss/client/impl.d476-526](../source/moss/client/impl.d#L476-L526)

### Key Atomic Operations

**renameat2 with RENAME\_EXCHANGE** [source/moss/client/impl.d50-56](../source/moss/client/impl.d#L50-L56):

```
extern (C) int renameat2(int olddirfd, const char* oldpath,
                         int newdirfd, const char* newpath, uint flags);
```

* Flag: `renameExchange = (1 << 1)` [source/moss/client/impl.d50](../source/moss/client/impl.d#L50-L50)
* Atomically swaps two directories at the kernel level
* System is never in an inconsistent state during swap
* Failure leaves system unchanged

**promoteStagingToLive()** [source/moss/client/impl.d476-495](../source/moss/client/impl.d#L476-L495):

1. Ensures `/usr` exists (creates if needed)
2. Calls `renameat2()` with `RENAME_EXCHANGE` flag
3. Swaps `/.moss/root/staging/usr` ↔ `/usr`
4. Enforces operation success or fails entire transaction

**archiveState()** [source/moss/client/impl.d503-526](../source/moss/client/impl.d#L503-L526):

1. Receives old state ID as parameter
2. Constructs path: `/.moss/root/<oldStateID>/usr`
3. Renames staged old system (now in staging) to archive location
4. Skips if old `/usr` was a symlink (legacy system)

**Sources:** [source/moss/client/impl.d476-526](../source/moss/client/impl.d#L476-L526)

## Design Patterns

### Dependency Injection

`MossClient` receives all configuration via its constructor [source/moss/client/impl.d108-158](../source/moss/client/impl.d#L108-L158) enabling testability:

* Installation root path (defaults to `/`)
* All subsystems initialized internally
* Dependencies passed to child components

### Callback Pattern

Download operations use callbacks for asynchronous event handling [source/moss/client/impl.d155-157](../source/moss/client/impl.d#L155-L157):

* `onComplete`: Triggers package caching
* `onFail`: Handles download errors
* `onProgress`: Updates UI progress bars

### ORM Pattern

Database models use annotations [source/moss/client/metadb.d34-132](../source/moss/client/metadb.d#L34-L132):

* `@Model`: Marks struct as database model
* `@PrimaryKey`: Designates primary key field
* `@AutoIncrement`: Enables auto-incrementing IDs
* Load/save methods generated automatically

### Plugin Pattern

The plugin architecture enables extensibility [source/moss/client/remoteplugin.d35-182](../source/moss/client/remoteplugin.d#L35-L182) [source/moss/client/cobbleplugin.d56-222](../source/moss/client/cobbleplugin.d#L56-L222):

* `RegistryPlugin` defines interface
* Multiple implementations for different sources
* Plugins registered with `RegistryManager.addPlugin()`
* Uniform querying via `queryProviders()` and `queryID()`

**Sources:** [source/moss/client/impl.d103-159](../source/moss/client/impl.d#L103-L159) [source/moss/client/metadb.d34-132](../source/moss/client/metadb.d#L34-L132) [source/moss/client/remoteplugin.d35-182](../source/moss/client/remoteplugin.d#L35-L182)

## Thread Safety

### UI Rendering Thread

moss uses a dedicated rendering thread to minimize screen updates [source/moss/client/impl.d63-98](../source/moss/client/impl.d#L63-L98):

```mermaid
flowchart TD

MAIN["Main Thread<br>Downloads<br>Caching"]
RENDERER["Renderer<br>(synchronized)"]
UITHR["UIThread<br>25 FPS loop"]
SCREEN["Screen Output"]

MAIN --> RENDERER
UITHR --> RENDERER
UITHR --> SCREEN
```

**UIThread** [source/moss/client/impl.d63-98](../source/moss/client/impl.d#L63-L98):

* Daemon thread running at 25 FPS (40ms interval)
* Calls `renderer.draw()` within synchronized block
* Minimizes screen flicker by batching updates
* Stopped via `stop()` method after transaction completes

**Renderer Synchronization** [source/moss/client/impl.d88-93](../source/moss/client/impl.d#L88-L93):

* All `renderer` access wrapped in `synchronized(renderer)`
* Main thread updates progress bars
* UI thread reads and renders
* Prevents data races on progress state

**Sources:** [source/moss/client/impl.d63-98](../source/moss/client/impl.d#L63-L98) [source/moss/client/impl.d350-376](../source/moss/client/impl.d#L350-L376)

### FetchController

The `FetchController` manages 4 worker threads [source/moss/client/impl.d111](../source/moss/client/impl.d#L111-L111) for parallel downloads:

* Thread-safe job queue
* Callbacks invoked from worker threads
* Cache operations synchronized [source/moss/client/impl.d554](../source/moss/client/impl.d#L554-L554)

**Sources:** [source/moss/client/impl.d111](../source/moss/client/impl.d#L111-L111) [source/moss/client/impl.d552-597](../source/moss/client/impl.d#L552-L597)