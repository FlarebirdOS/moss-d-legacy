# Package Format

Relevant source files

* [meson.build](../meson.build)
* [source/moss/client/cli/inspect.d](../source/moss/client/cli/inspect.d)
* [source/moss/client/cobbleplugin.d](../source/moss/client/cobbleplugin.d)
* [source/moss/client/installdb.d](../source/moss/client/installdb.d)
* [source/moss/client/metadb.d](../source/moss/client/metadb.d)
* [source/moss/client/remoteplugin.d](../source/moss/client/remoteplugin.d)

This document describes the `.stone` binary package format used by moss and explains how moss-d-legacy reads and processes these packages. The `.stone` format is a multi-payload archive containing package metadata, file layouts, and content indices.

For information about how packages are stored in the system cache, see [Storage and Caching](3.5-storage-and-caching). For details on how metadata is queried through plugins, see [Plugin Architecture](3.3-plugin-architecture).

## Overview

The `.stone` package format is a binary archive format that contains multiple typed payloads. Each `.stone` file represents a single installable package. The format is designed around content-addressable storage, where files are referenced by their cryptographic hashes rather than paths.

moss interacts with three types of `.stone` archives:

* **Package files** (`.stone`): Individual installable packages
* **Manifest files** (`manifest.*.bin`): Build-time manifests
* **Index files** (`stone.index`): Repository metadata aggregating multiple packages

The binary format is handled by the `libmoss_format_binary` library, which moss links statically [meson.build40](../meson.build#L40-L40)

Sources: [meson.build1-100](../meson.build#L1-L100) [source/moss/client/cli/inspect.d41-46](../source/moss/client/cli/inspect.d#L41-L46)

## File Structure

```mermaid
flowchart TD

HEADER[".stone File Header"]
PAYLOADS["Multiple Payloads"]
PH1["Payload Header 1"]
PC1["Compressed Content 1"]
PH2["Payload Header 2"]
PC2["Compressed Content 2"]
PH3["Payload Header 3"]
PC3["Compressed Content 3"]
TYPE["PayloadType enum<br>(Meta, Layout, Index)"]
COMPRESSION["Compression type"]
NUMREC["Number of records"]
STORED["Stored size (compressed)"]
PLAIN["Plain size (uncompressed)"]
META["MetaPayload<br>Package metadata"]
LAYOUT["LayoutPayload<br>File system layout"]
INDEX["IndexPayload<br>Content index"]

PAYLOADS --> PH1
PH1 --> TYPE
PH1 --> COMPRESSION
PH1 --> NUMREC
PH1 --> STORED
PH1 --> PLAIN
TYPE --> META
TYPE --> LAYOUT
TYPE --> INDEX

subgraph subGraph3 ["Payload Types"]
    META
    LAYOUT
    INDEX
end

subgraph subGraph2 ["Payload Header Fields"]
    TYPE
    COMPRESSION
    NUMREC
    STORED
    PLAIN
end

subgraph subGraph1 ["Payload Structure"]
    PH1
    PC1
    PH2
    PC2
    PH3
    PC3
    PH1 --> PC1
    PC1 --> PH2
    PH2 --> PC2
    PC2 --> PH3
    PH3 --> PC3
end

subgraph subGraph0 ["Binary .stone File"]
    HEADER
    PAYLOADS
    HEADER --> PAYLOADS
end
```

**Binary .stone Archive Structure**

Each `.stone` file begins with a file header identifying it as a moss archive. Following the header are one or more payloads, each with its own header describing the payload type, compression method, and size information. The inspect command displays this structure [source/moss/client/cli/inspect.d98-125](../source/moss/client/cli/inspect.d#L98-L125)

Sources: [source/moss/client/cli/inspect.d98-125](../source/moss/client/cli/inspect.d#L98-L125)

## Reading Package Files

```mermaid
flowchart TD

STONEFILE[".stone file"]
READER["Reader<br>moss.format.binary.reader"]
HEADERS["reader.headers"]
PAYLOADS["reader.payloads"]
METAPAYLOAD["MetaPayload"]
LAYOUTPAYLOAD["LayoutPayload"]
INDEXPAYLOAD["IndexPayload"]
METADB["MetaDB.install()"]
LAYOUTDB["LayoutDB.install()"]
SYSCACHE["SystemCache.install()"]

STONEFILE --> READER
READER --> HEADERS
READER --> PAYLOADS
PAYLOADS --> METAPAYLOAD
PAYLOADS --> LAYOUTPAYLOAD
PAYLOADS --> INDEXPAYLOAD
METAPAYLOAD --> METADB
LAYOUTPAYLOAD --> LAYOUTDB
INDEXPAYLOAD --> SYSCACHE
```

**Package Reading Flow**

moss uses the `Reader` class from `libmoss_format_binary` to read `.stone` files. The reader provides access to headers and typed payloads. The inspect command demonstrates basic reading [source/moss/client/cli/inspect.d84-126](../source/moss/client/cli/inspect.d#L84-L126):

```
auto reader = new Reader(File(packageName, "rb"));
foreach (hdr; reader.headers)
{
    // Access header properties: type, compression, numRecords, etc.
    switch (hdr.type)
    {
    case PayloadType.Meta:
        printMeta(hdr.payload);
        break;
    case PayloadType.Layout:
        printLayout(hdr.payload);
        break;
    case PayloadType.Index:
        printIndex(hdr.payload);
        break;
    }
}
```

The `CobblePlugin` demonstrates loading a local `.stone` file [source/moss/client/cobbleplugin.d80-107](../source/moss/client/cobbleplugin.d#L80-L107):

| Step | Action | Code Location |
| --- | --- | --- |
| 1. Open file | Create `Reader` with file handle | [source/moss/client/cobbleplugin.d82-83](../source/moss/client/cobbleplugin.d#L82-L83) |
| 2. Validate | Check `reader.fileType == MossFileType.Binary` | [source/moss/client/cobbleplugin.d88-91](../source/moss/client/cobbleplugin.d#L88-L91) |
| 3. Extract metadata | Get `MetaPayload` via `reader.payload!MetaPayload` | [source/moss/client/cobbleplugin.d92-96](../source/moss/client/cobbleplugin.d#L92-L96) |
| 4. Compute hash | Calculate SHA256 of file | [source/moss/client/cobbleplugin.d97](../source/moss/client/cobbleplugin.d#L97-L97) |
| 5. Add URI info | Store `file://` URI and size | [source/moss/client/cobbleplugin.d98-103](../source/moss/client/cobbleplugin.d#L98-L103) |
| 6. Install metadata | Store in `MetaDB` | [source/moss/client/cobbleplugin.d104-106](../source/moss/client/cobbleplugin.d#L104-L106) |

Sources: [source/moss/client/cli/inspect.d80-126](../source/moss/client/cli/inspect.d#L80-L126) [source/moss/client/cobbleplugin.d80-107](../source/moss/client/cobbleplugin.d#L80-L107)

## Payload Types

### MetaPayload

The `MetaPayload` contains package metadata as key-value records. Each record has a `RecordTag` identifying the field and a `RecordType` identifying the value type [source/moss/client/metadb.d29](../source/moss/client/metadb.d#L29-L29)

```mermaid
flowchart TD

METAPAYLOAD["MetaPayload"]
RECORDS["Record pairs"]
TAG["RecordTag<br>(field identifier)"]
TYPE["RecordType<br>(value type)"]
VALUE["Value"]
NAME["Name"]
VERSION["Version"]
ARCH["Architecture"]
SUMMARY["Summary"]
DESC["Description"]
DEPENDS["Depends"]
PROVIDES["Provides"]
PKGHASH["PackageHash"]
PKGURI["PackageURI"]
PKGSIZE["PackageSize"]
STRING["String"]
UINT64["Uint64"]
DEPENDENCY["Dependency"]
PROVIDER["Provider"]

METAPAYLOAD --> RECORDS
RECORDS --> TAG
RECORDS --> TYPE
RECORDS --> VALUE
TAG --> NAME
TAG --> VERSION
TAG --> DEPENDS
TAG --> PROVIDES
TYPE --> STRING
TYPE --> UINT64
TYPE --> DEPENDENCY
TYPE --> PROVIDER

subgraph RecordTypes ["RecordTypes"]
    STRING
    UINT64
    DEPENDENCY
    PROVIDER
end

subgraph subGraph1 ["Common RecordTags"]
    NAME
    VERSION
    ARCH
    SUMMARY
    DESC
    DEPENDS
    PROVIDES
    PKGHASH
    PKGURI
    PKGSIZE
end

subgraph subGraph0 ["Record Structure"]
    TAG
    TYPE
    VALUE
end
```

**MetaPayload Record Structure**

The `MetaDB.insertPayload` method processes these records into a `MetaEntry` structure [source/moss/client/metadb.d350-444](../source/moss/client/metadb.d#L350-L444):

| RecordTag | RecordType | Stored In | Purpose |
| --- | --- | --- | --- |
| `Name` | String | `entry.name` | Package name |
| `Version` | String | `entry.versionIdentifier` | Human-readable version |
| `Architecture` | String | `entry.architecture` | Target architecture (e.g., "x86\_64") |
| `Summary` | String | `entry.summary` | One-line description |
| `Description` | String | `entry.description` | Full description |
| `Release` | Uint64 | `entry.sourceRelease` | Source package release number |
| `BuildRelease` | Uint64 | `entry.buildRelease` | Build-specific release number |
| `SourceID` | String | `entry.sourceID` | Source package identifier |
| `Homepage` | String | `entry.homepage` | Project homepage URL |
| `License` | String | `entry.licenses[]` | License identifier (multiple allowed) |
| `Depends` | Dependency | `entry.dependencies[]` | Runtime dependencies |
| `Provides` | Provider | `entry.providers[]` | Provided capabilities |
| `PackageHash` | String | `entry.hash`, `entry.pkgID` | Content hash (also used as package ID) |
| `PackageURI` | String | `entry.uri` | Download URI (relative to repo) |
| `PackageSize` | Uint64 | `entry.downloadSize` | Download size in bytes |

The inspect command displays metadata records [source/moss/client/cli/inspect.d131-173](../source/moss/client/cli/inspect.d#L131-L173) showing the type and value of each field.

Sources: [source/moss/client/metadb.d29](../source/moss/client/metadb.d#L29-L29) [source/moss/client/metadb.d350-444](../source/moss/client/metadb.d#L350-L444) [source/moss/client/cli/inspect.d131-173](../source/moss/client/cli/inspect.d#L131-L173)

### LayoutPayload

The `LayoutPayload` describes the filesystem layout of installed files. Each entry maps a target path to either a content hash (for regular files) or a symlink source [source/moss/client/cli/inspect.d178-203](../source/moss/client/cli/inspect.d#L178-L203):

```
foreach (entry; layout)
{
    switch (entry.entry.type)
    {
    case FileType.Regular:
        // /usr/bin/example -> hash123abc [Regular]
        writefln!"  - /usr/%s -> %s [%s]"(entry.target,
                entry.digestString(), to!string(entry.entry.type));
        break;
    case FileType.Symlink:
        // /usr/bin/example -> ../lib/example [Symlink]
        writefln!"  - /usr/%s -> %s [%s]"(entry.target,
                entry.symlinkSource(), to!string(entry.entry.type));
        break;
    }
}
```

Files are referenced by their content hash, enabling deduplication in the system cache.

Sources: [source/moss/client/cli/inspect.d178-203](../source/moss/client/cli/inspect.d#L178-L203)

### IndexPayload

The `IndexPayload` lists all unique content blobs in the package, indexed by their hash. Each entry includes the content hash and uncompressed size [source/moss/client/cli/inspect.d208-219](../source/moss/client/cli/inspect.d#L208-L219):

```
foreach (entry; index)
{
    immutable auto entrySize = cast(double) entry.contentSize;
    stdout.writefln!"  - %s [size: %s]"(cast(string) entry.digestString(),
            formattedSizePadding(entrySize));
}
```

This payload enables the content-addressable storage system, where files are stored once by hash and referenced multiple times.

Sources: [source/moss/client/cli/inspect.d208-219](../source/moss/client/cli/inspect.d#L208-L219)

## MetaEntry Storage Model

```mermaid
classDiagram
    class MetaEntry {
        +string pkgID
        +string name
        +string versionIdentifier
        +uint64_t sourceRelease
        +uint64_t buildRelease
        +string architecture
        +string summary
        +string description
        +string sourceID
        +string homepage
        +string[] licenses
        +Dependency[] dependencies
        +Provider[] providers
        +string uri
        +string hash
        +uint64_t downloadSize
    }
    class ProviderMap {
        +string identifier
        +string[] pkgIDs
    }
    class Dependency {
        +string name
        +ProviderType type
    }
    class Provider {
        +string name
        +ProviderType type
    }
    MetaEntry --> Dependency : dependencies
    MetaEntry --> Provider : providers
    ProviderMap --> MetaEntry : reverse lookup
```

**MetaEntry ORM Structure**

The `MetaEntry` struct is the ORM model for storing package metadata in the database [source/moss/client/metadb.d51-132](../source/moss/client/metadb.d#L51-L132) It is decorated with `@Model` to enable database persistence. The `pkgID` field (typically the package hash) serves as the primary key [source/moss/client/metadb.d56](../source/moss/client/metadb.d#L56-L56)

The `ProviderMap` struct creates a reverse index from provider identifiers to package IDs [source/moss/client/metadb.d34-45](../source/moss/client/metadb.d#L34-L45) enabling efficient lookup of packages that satisfy a given dependency. When a package is installed, the `insertProvider` method updates this mapping [source/moss/client/metadb.d458-476](../source/moss/client/metadb.d#L458-L476)

Sources: [source/moss/client/metadb.d34-45](../source/moss/client/metadb.d#L34-L45) [source/moss/client/metadb.d51-132](../source/moss/client/metadb.d#L51-L132) [source/moss/client/metadb.d458-476](../source/moss/client/metadb.d#L458-L476)

## Repository Index Files

Repository index files (`stone.index`) are special `.stone` archives that contain only `MetaPayload` entries—one for each package in the repository. These files enable moss to query available packages without downloading individual `.stone` files.

The `RemotePlugin` loads index files into its `MetaDB` [source/moss/client/remoteplugin.d58-61](../source/moss/client/remoteplugin.d#L58-L61):

```
auto loadFromIndex(string indexFile) @safe
{
    return db.loadFromIndex(indexFile);
}
```

The `MetaDB.loadFromIndex` method processes the index [source/moss/client/metadb.d234-284](../source/moss/client/metadb.d#L234-L284):

| Step | Action | Code Location |
| --- | --- | --- |
| 1. Open index | Create `Reader` for index file | [source/moss/client/metadb.d240](../source/moss/client/metadb.d#L240-L240) |
| 2. Wipe existing | Clear all `MetaEntry` and `ProviderMap` records | [source/moss/client/metadb.d246-257](../source/moss/client/metadb.d#L246-L257) |
| 3. Rebuild schema | Recreate database models | [source/moss/client/metadb.d258-262](../source/moss/client/metadb.d#L258-L262) |
| 4. Process payloads | Iterate `reader.payloads!MetaPayload` | [source/moss/client/metadb.d266](../source/moss/client/metadb.d#L266-L266) |
| 5. Insert records | Call `insertPayload` for each | [source/moss/client/metadb.d269-273](../source/moss/client/metadb.d#L269-L273) |
| 6. Update transaction | Commit database changes | [source/moss/client/metadb.d278](../source/moss/client/metadb.d#L278-L278) |

Each `MetaPayload` in the index includes `PackageURI` and `PackageHash` fields, enabling the `RemotePlugin` to construct download jobs [source/moss/client/remoteplugin.d141-150](../source/moss/client/remoteplugin.d#L141-L150)

Sources: [source/moss/client/remoteplugin.d58-61](../source/moss/client/remoteplugin.d#L58-L61) [source/moss/client/metadb.d234-284](../source/moss/client/metadb.d#L234-L284) [source/moss/client/remoteplugin.d141-150](../source/moss/client/remoteplugin.d#L141-L150)

## Content-Addressable Design

The `.stone` format is designed around content-addressable storage:

1. **Files stored by hash**: Regular files in the `LayoutPayload` reference content by cryptographic hash, not by path
2. **Deduplication**: Identical files across packages share the same storage in `SystemCache`
3. **Integrity**: Hash-based references enable automatic integrity verification
4. **Package identification**: The package itself is identified by its hash (`PackageHash` becomes `pkgID`)

This design enables moss's efficient storage system where assets are stored once in `/.moss/assets/<hash>` and referenced by multiple packages through hardlinks.

Sources: [source/moss/client/metadb.d382-384](../source/moss/client/metadb.d#L382-L384) [source/moss/client/cli/inspect.d190-192](../source/moss/client/cli/inspect.d#L190-L192)