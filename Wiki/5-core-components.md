# Core Components

Relevant source files

* [source/moss/client/impl.d](../source/moss/client/impl.d)
* [source/moss/client/installation.d](../source/moss/client/installation.d)
* [source/moss/client/progressbar.d](../source/moss/client/progressbar.d)
* [source/moss/client/statedb.d](../source/moss/client/statedb.d)
* [source/moss/client/systemcache.d](../source/moss/client/systemcache.d)
* [source/moss/client/systemroot.d](../source/moss/client/systemroot.d)

This document provides an overview of the internal components that form the foundation of moss's functionality. These components handle system state tracking, filesystem operations, caching, and user interface abstractions. Together, they enable moss's transactional package management with atomic updates and rollback capabilities.

For detailed information on specific subsystems, see:

* State tracking and rollback: [State Management](5.1-state-management)
* Transaction lifecycle and dependency resolution: [Transaction System](5.2-transaction-system)
* Atomic filesystem operations: [Filesystem Operations](5.3-filesystem-operations)
* Console output and progress tracking: [User Interface](5.4-user-interface)

## Component Architecture

The core components operate as an integrated system orchestrated by `MossClient`. Each component has a specific responsibility and communicates through well-defined interfaces.

```mermaid
flowchart TD

MC["MossClient"]
INSTALL["Installation<br>Path Manager"]
STATEDB["StateDB<br>State History"]
INSTALLDB["InstallDB<br>Package Metadata"]
LAYOUTDB["LayoutDB<br>File Layouts"]
SYSCACHE["SystemCache<br>Asset Deduplication"]
SYSROOT["SystemRoot<br>Filesystem Builder"]
UI["UserInterface<br>Console I/O"]
RENDERER["Renderer<br>Dynamic Display"]
PROGBAR["ProgressBar<br>Visual Feedback"]
REGISTRY["RegistryManager"]
REMOTEMGR["RemoteManager"]
FETCHCTRL["FetchController"]

MC --> INSTALL
MC --> STATEDB
MC --> INSTALLDB
MC --> LAYOUTDB
MC --> SYSCACHE
MC --> UI
MC --> REGISTRY
MC --> REMOTEMGR
MC --> FETCHCTRL
INSTALLDB --> INSTALL
STATEDB --> INSTALL
LAYOUTDB --> INSTALL
SYSCACHE --> INSTALL
SYSROOT --> INSTALL

subgraph subGraph5 ["External Systems"]
    REGISTRY
    REMOTEMGR
    FETCHCTRL
end

subgraph subGraph4 ["User Interface"]
    UI
    RENDERER
    PROGBAR
    UI --> RENDERER
    RENDERER --> PROGBAR
end

subgraph subGraph3 ["Storage Management"]
    SYSCACHE
    SYSROOT
    SYSCACHE --> SYSROOT
    SYSROOT --> SYSCACHE
end

subgraph subGraph2 ["State and Metadata"]
    STATEDB
    INSTALLDB
    LAYOUTDB
end

subgraph subGraph1 ["System Context"]
    INSTALL
end

subgraph subGraph0 ["Central Orchestrator"]
    MC
end
```

**Sources:** [source/moss/client/impl.d103-158](../source/moss/client/impl.d#L103-L158)

### MossClient - System Orchestrator

`MossClient` serves as the primary entry point and coordinator for all core subsystems. It initializes all components, manages their lifecycle, and orchestrates complex operations like transaction application.

**Key Responsibilities:**

* Component initialization and lifecycle management
* Transaction execution coordination
* Progress tracking and user feedback
* Filesystem finalization and atomic swapping

The client maintains references to all major components and provides property accessors for controlled access to subsystems.

**Sources:** [source/moss/client/impl.d103-170](../source/moss/client/impl.d#L103-L170)

### Installation - Path Management

The `Installation` class abstracts filesystem paths and system context. It provides methods for constructing paths within the moss directory structure and detects the active system state.

**Key Features:**

* Mutability detection (read-only vs read-write access)
* Active state ID detection from `/usr/.stateID` or symlink analysis
* Path construction helpers: `joinPath()`, `dbPath()`, `cachePath()`, `assetsPath()`, `rootPath()`, `stagingPath()`
* Directory structure initialization

**Sources:** [source/moss/client/installation.d47-228](../source/moss/client/installation.d#L47-L228)

### StateDB - State Tracking

`StateDB` maintains a persistent history of system states. Each state represents a complete system configuration with a set of installed packages. States enable rollback and system history browsing.

**State Model:**

* `id`: Auto-incrementing unique identifier (`StateID`)
* `summary`: Human-readable description
* `description`: Detailed information
* `pkgIDs`: Array of package identifiers in this state
* `tsCreated`: Unix timestamp of creation
* `type`: State type (currently only `Transaction`)

**Sources:** [source/moss/client/statedb.d55-86](../source/moss/client/statedb.d#L55-L86) [source/moss/client/statedb.d93-208](../source/moss/client/statedb.d#L93-L208)

### SystemCache - Asset Storage

`SystemCache` implements content-addressable storage for package assets with automatic deduplication and reference counting. Assets are stored by their hash, allowing multiple packages to share identical files without duplication.

**Storage Structure:**

```
/.moss/assets/v2/<hash[0:2]>/<hash[2:4]>/<hash[4:6]>/<full-hash>
```

**CacheEntry Model:**

* `id`: Asset hash (primary key)
* `refCount`: Number of references to this asset

The cache provides two installation strategies:

* **Memory-based**: Uses temporary files and memory mapping for environments with sufficient RAM
* **Disk-based**: Uses `copy_file_range()` for low-memory installations

**Sources:** [source/moss/client/systemcache.d47-58](../source/moss/client/systemcache.d#L47-L58) [source/moss/client/systemcache.d66-323](../source/moss/client/systemcache.d#L66-L323)

### SystemRoot - Filesystem Builder

`SystemRoot` constructs new system installations by assembling cached assets into a coherent filesystem tree. It operates in the staging directory and maintains proper ordering of operations.

**Key Components:**

| Component | Type | Purpose |
| --- | --- | --- |
| `EntryTree` | Red-Black Tree | Orders entries by path depth for correct creation sequence |
| `EntrySet` | Struct | Represents file/directory/symlink with metadata |

The tree ordering ensures parent directories are created before their children, preventing filesystem operation failures.

**Sources:** [source/moss/client/systemroot.d36-40](../source/moss/client/systemroot.d#L36-L40) [source/moss/client/systemroot.d46-141](../source/moss/client/systemroot.d#L46-L141)

## Initialization Sequence

The following diagram illustrates how `MossClient` initializes all core components during construction:

```mermaid
sequenceDiagram
  participant Main/Command
  participant MossClient
  participant Installation
  participant FetchController
  participant UserInterface
  participant InstallDB
  participant SystemCache
  participant StateDB
  participant LayoutDB
  participant RegistryManager

  Main/Command->>MossClient: new MossClient(root)
  MossClient->>FetchController: new FetchController(4 workers)
  MossClient->>UserInterface: new UserInterface()
  MossClient->>Installation: new Installation(root)
  MossClient->>Installation: ensureDirectories()
  Installation-->>MossClient: directories created
  MossClient->>RegistryManager: new RegistryManager()
  MossClient->>InstallDB: new InstallDB(installation)
  MossClient->>InstallDB: connect()
  InstallDB-->>MossClient: connection result
  MossClient->>SystemCache: new SystemCache(installation)
  MossClient->>SystemCache: connect()
  SystemCache-->>MossClient: connection result
  MossClient->>StateDB: new StateDB(installation)
  MossClient->>StateDB: connect()
  StateDB-->>MossClient: connection result
  MossClient->>LayoutDB: new LayoutDB(installation)
  MossClient->>LayoutDB: connect()
  LayoutDB-->>MossClient: connection result
  note over MossClient: Initialize plugins and
  MossClient->>MossClient: Setup fetch callbacks
  MossClient-->>Main/Command: Client ready
```

**Sources:** [source/moss/client/impl.d108-158](../source/moss/client/impl.d#L108-L158)

## Database Layer

All database components use the LMDB key-value store through moss's ORM abstraction. Each database has specific responsibilities:

```mermaid
flowchart TD

SDB["StateDB<br>/.moss/db/state"]
IDB["InstallDB<br>/.moss/db/install"]
LDB["LayoutDB<br>/.moss/db/layout"]
CDB["SystemCache DB<br>/.moss/db/syscache"]
STATE["State<br>id, pkgIDs, timestamp"]
META["MetaEntry<br>package metadata"]
LAYOUT["LayoutEntry<br>file layouts"]
CENTRY["CacheEntry<br>id, refCount"]
CONNECT["connect()<br>Open database"]
CREATE["createModel()<br>Initialize tables"]
CLOSE["close()<br>Release resources"]

SDB --> STATE
IDB --> META
LDB --> LAYOUT
CDB --> CENTRY
SDB --> CONNECT
IDB --> CONNECT
LDB --> CONNECT
CDB --> CONNECT

subgraph subGraph2 ["Connection Lifecycle"]
    CONNECT
    CREATE
    CLOSE
end

subgraph subGraph1 ["Data Models"]
    STATE
    META
    LAYOUT
    CENTRY
end

subgraph subGraph0 ["Database Components"]
    SDB
    IDB
    LDB
    CDB
end
```

**Connection Pattern:**

Each database follows the same initialization pattern:

1. Determine database path using `Installation.dbPath()`
2. Check mutability (read-only vs read-write)
3. Open database with appropriate flags
4. Create ORM models if in read-write mode
5. Return success or failure result

**Sources:** [source/moss/client/statedb.d110-136](../source/moss/client/statedb.d#L110-L136) [source/moss/client/systemcache.d87-114](../source/moss/client/systemcache.d#L87-L114)

## Progress Tracking System

The progress tracking system provides real-time feedback to users during long-running operations. It uses a dedicated UI thread to minimize screen updates and provide smooth visual feedback.

```mermaid
flowchart TD

MAIN["Main Thread<br>Transaction Logic"]
UI["UIThread<br>Rendering Loop"]
RENDERER["Renderer<br>Manages Renderables"]
LABEL["Label<br>Static Text"]
PROGBAR["ProgressBar<br>Visual Progress"]
FETCH["Fetch Progress<br>4 workers × bars"]
DL["Download Progress<br>Total progress"]
CACHE["Cache Progress<br>Asset installation"]
BLIT["Blit Progress<br>Filesystem assembly"]

MAIN --> RENDERER
UI --> RENDERER
PROGBAR --> FETCH
PROGBAR --> DL
PROGBAR --> CACHE
PROGBAR --> BLIT
MAIN --> FETCH
MAIN --> DL
MAIN --> CACHE
MAIN --> BLIT
UI --> RENDERER

subgraph subGraph2 ["Progress Types"]
    FETCH
    DL
    CACHE
    BLIT
end

subgraph subGraph1 ["Rendering Components"]
    RENDERER
    LABEL
    PROGBAR
    RENDERER --> LABEL
    RENDERER --> PROGBAR
end

subgraph subGraph0 ["Threading Model"]
    MAIN
    UI
end
```

**UI Thread Characteristics:**

| Aspect | Implementation |
| --- | --- |
| Type | Daemon thread |
| Update Rate | 25 FPS (40ms interval) |
| Synchronization | `synchronized(renderer)` |
| Lifecycle | Starts before work, stops after completion |

The `UIThread` class runs a loop that calls `renderer.draw()` at regular intervals, allowing the main thread to update progress values without blocking on console I/O.

**Sources:** [source/moss/client/impl.d63-98](../source/moss/client/impl.d#L63-L98) [source/moss/client/impl.d350-351](../source/moss/client/impl.d#L350-L351)

## ProgressBar Rendering

`ProgressBar` components render visual progress indicators with different colors for different operation types:

**Progress Bar Types:**

| Type | Color | Use Case |
| --- | --- | --- |
| `Standard` | Cyan | Generic operations |
| `Download` | Green | Network downloads |
| `Cacher` | Red | Asset caching |
| `Blitter` | Magenta | Filesystem assembly |

The progress bar adapts to the terminal type (UTF-8, Linux console, or dumb terminals) by selecting appropriate glyphs:

* **UTF-8**: ◻ (empty) and ◼ (full)
* **Linux console**: \u2591 and \u2588 (CP-437 block characters)
* **Dumb terminals**: `=` and `#`

**Sources:** [source/moss/client/progressbar.d27-33](../source/moss/client/progressbar.d#L27-L33) [source/moss/client/progressbar.d72-99](../source/moss/client/progressbar.d#L72-L99) [source/moss/client/progressbar.d113-128](../source/moss/client/progressbar.d#L113-L128)

## Component Lifecycle

The typical lifecycle of core components follows this pattern:

```mermaid
stateDiagram-v2
    [*] --> Construction : "new MossClient()"
    Construction --> Connection : "connect() on all DBs"
    Connection --> Ready : "All connections succeed"
    Connection --> Error : "Connection fails"
    Ready --> Working : "applyTransaction()"
    Working --> Rendering : "Start UIThread"
    Rendering --> Fetching : "Download packages"
    Fetching --> Caching : "Install to SystemCache"
    Caching --> Building : "SystemRoot.apply()"
    Building --> Finalizing : "finalizeRoot()"
    Finalizing --> Swapping : "promoteStagingToLive()"
    Swapping --> Archiving : "archiveState()"
    Archiving --> Complete : "Stop UIThread"
    Complete --> Closing : "close()"
    Closing --> [*] : "close()"
    Error --> [*]
```

**Critical State Transitions:**

1. **Construction → Connection**: All databases must connect successfully
2. **Ready → Working**: Transaction begins, state is created
3. **Building → Finalizing**: Staging tree is complete
4. **Finalizing → Swapping**: Point of no return - atomic swap occurs
5. **Swapping → Archiving**: Old state is preserved for rollback

**Sources:** [source/moss/client/impl.d244-401](../source/moss/client/impl.d#L244-L401)

## Atomic Operations

The core components enable atomic system updates through careful coordination:

**Atomic Swap Mechanism:**

```mermaid
sequenceDiagram
  participant MossClient
  participant SystemRoot
  participant Filesystem

  note over MossClient,Filesystem: Preparation Phase
  MossClient->>SystemRoot: pushEntries(layouts)
  MossClient->>SystemRoot: apply(blitBar)
  SystemRoot->>Filesystem: Build in /.moss/root/staging/usr
  note over MossClient,Filesystem: Finalization Phase
  MossClient->>MossClient: finalizeRoot()
  MossClient->>Filesystem: Write .stateID file
  MossClient->>MossClient: updateRootLayout()
  MossClient->>Filesystem: Update symlinks
  note over MossClient,Filesystem: Atomic Swap
  MossClient->>MossClient: promoteStagingToLive()
  MossClient->>Filesystem: renameat2(staging/usr, /usr, RENAME_EXCHANGE)
  Filesystem-->>MossClient: Atomic swap complete
  note over MossClient,Filesystem: Archival
  MossClient->>MossClient: archiveState(oldStateID)
  MossClient->>Filesystem: Rename staging/usr to /.moss/root/N/usr
  Filesystem-->>MossClient: Old state preserved
```

The `renameat2()` system call with `RENAME_EXCHANGE` flag provides kernel-level atomicity. The system is never in an inconsistent state during the swap.

**Sources:** [source/moss/client/impl.d410-526](../source/moss/client/impl.d#L410-L526) [source/moss/client/impl.d50-56](../source/moss/client/impl.d#L50-L56)

## Error Handling

All database operations return typed results using the `Optional` pattern:

```
Optional!(Success, Failure)
```

Components check mutability before attempting write operations and return appropriate errors:

| Error Condition | Handling |
| --- | --- |
| Read-only mode | Return `Failure` on write attempts |
| Missing database | Create if read-write, error if read-only |
| Connection failure | Fatal error via `fatalf()` |
| Operation failure | Return `Failure` with message |

**Sources:** [source/moss/client/statedb.d88](../source/moss/client/statedb.d#L88-L88) [source/moss/client/statedb.d110-136](../source/moss/client/statedb.d#L110-L136)

## Reference Counting

`SystemCache` implements reference counting for garbage collection of unused assets:

**Reference Count Management:**

```mermaid
flowchart TD

INSTALL["Package Install"]
REFCOUNT["CacheEntry.refCount"]
REMOVE["Package Remove"]
GC["Garbage Collection<br>Delete asset"]
NEW["New Asset<br>refCount = 0"]
USED["In Use<br>refCount > 0"]
DEAD["Unused<br>refCount = 0"]

INSTALL --> REFCOUNT
REMOVE --> REFCOUNT
REFCOUNT --> GC
DEAD --> GC

subgraph subGraph0 ["Asset Lifecycle"]
    NEW
    USED
    DEAD
    NEW --> USED
    USED --> DEAD
end
```

When a package is installed, assets are added to the cache with initial reference count of 0. The actual reference counting occurs during higher-level operations. When packages are removed, reference counts are decremented, and assets with zero references can be garbage collected.

**Sources:** [source/moss/client/systemcache.d47-58](../source/moss/client/systemcache.d#L47-L58) [source/moss/client/systemcache.d209-211](../source/moss/client/systemcache.d#L209-L211) [source/moss/client/systemcache.d269-271](../source/moss/client/systemcache.d#L269-L271)

## Directory Structure

The core components work with a well-defined directory layout:

```
/                           # Installation root
├── .moss/                  # moss system directory
│   ├── db/                 # All databases
│   │   ├── state           # State history
│   │   ├── install         # Installed packages
│   │   ├── layout          # File layouts
│   │   └── syscache        # Cache reference counts
│   ├── cache/              # Downloaded packages
│   │   ├── downloads/      # Package downloads
│   │   └── content/        # Temporary content extraction
│   ├── remotes/            # Remote repository indices
│   ├── assets/             # Content-addressable storage
│   │   └── v2/             # Version 2 layout
│   │       └── <hash>      # Assets by hash
│   └── root/               # Installation states
│       ├── staging/        # Transaction assembly
│       │   └── usr/        # Staging system root
│       ├── 1/              # Archived state 1
│       ├── 2/              # Archived state 2
│       └── N/              # Archived state N
└── usr/                    # Active system root
    └── .stateID            # Current state ID
```

**Path Construction:**

Each component uses `Installation` methods to construct paths:

| Method | Path |
| --- | --- |
| `joinPath(...)` | Root-relative path |
| `dbPath(...)` | Database path (`.moss/db/...`) |
| `cachePath(...)` | Cache path (`.moss/cache/...`) |
| `assetsPath(...)` | Asset path (`.moss/assets/...`) |
| `rootPath(...)` | State root path (`.moss/root/...`) |
| `stagingPath(...)` | Staging path (`.moss/root/staging/...`) |

**Sources:** [source/moss/client/installation.d154-213](../source/moss/client/installation.d#L154-L213)

## Component Communication

Components communicate through direct method calls and callback mechanisms:

**Callback System:**

The `FetchController` uses a signal-based callback system for asynchronous download events:

```mermaid
flowchart TD

FC["FetchController"]
MC["MossClient"]
PB["ProgressBar[]<br>Fetch progress"]
SC["SystemCache"]
IDB["InstallDB"]
LDB["LayoutDB"]

FC --> MC
FC --> MC
FC --> MC
MC --> PB
MC --> SC
MC --> IDB
MC --> LDB
```

When downloads complete, `MossClient.onComplete()` is invoked, which updates download progress and triggers `cachePackage()` to install the asset into `SystemCache` and update metadata databases.

**Sources:** [source/moss/client/impl.d154-158](../source/moss/client/impl.d#L154-L158) [source/moss/client/impl.d528-596](../source/moss/client/impl.d#L528-L596)

## Summary

The core components form a cohesive system that enables moss's transactional package management:

* **MossClient**: Orchestrates all operations and manages component lifecycle
* **Installation**: Provides filesystem context and path abstractions
* **StateDB**: Maintains system state history for rollback capability
* **SystemCache**: Implements efficient asset storage with deduplication
* **SystemRoot**: Builds filesystem trees from cached assets
* **ProgressBar/Renderer**: Provides real-time user feedback

These components work together to deliver atomic updates with full rollback support, efficient storage through deduplication, and clear user feedback throughout operations.

For implementation details on specific subsystems, see the child pages: [State Management](5.1-state-management), [Transaction System](5.2-transaction-system), [Filesystem Operations](5.3-filesystem-operations), and [User Interface](5.4-user-interface).