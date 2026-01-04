# CLI Commands

Relevant source files

* [source/main.d](../source/main.d)
* [source/moss/client/cli/info.d](../source/moss/client/cli/info.d)
* [source/moss/client/cli/install.d](../source/moss/client/cli/install.d)
* [source/moss/client/cli/list.d](../source/moss/client/cli/list.d)
* [source/moss/client/cli/list\_available.d](../source/moss/client/cli/list_available.d)
* [source/moss/client/cli/list\_installed.d](../source/moss/client/cli/list_installed.d)
* [source/moss/client/cli/package.d](../source/moss/client/cli/package.d)
* [source/moss/client/cli/search.d](../source/moss/client/cli/search.d)

The moss package manager provides a command-line interface for all package management operations. This page documents the command structure, global options, and provides an overview of all available commands. Detailed usage for specific command groups is covered in subsections: [Package Installation](4.2-package-installation), [Package Information and Search](4.3-package-information-and-search), [Remote Repository Management](4.4-remote-repository-management), and [Package Inspection](4.5-package-inspection).

For information about the underlying client orchestration that executes these commands, see [MossClient Orchestration](3.2-mossclient-orchestration).

## Entry Point and Command Initialization

The moss executable begins at `main()` in [source/main.d32-44](../source/main.d#L32-L44) which configures logging based on TTY detection and delegates to `MossCLI.construct()`. The `MossCLI` struct serves as the root command, defined in [source/moss/client/cli/package.d58-108](../source/moss/client/cli/package.d#L58-L108)

```mermaid
sequenceDiagram
  participant main()
  participant MossCLI.construct()
  participant cliProcessor!MossCLI
  participant Command Instances

  main()->>main(): "configureLogger()"
  main()->>MossCLI.construct(): "construct(args)"
  MossCLI.construct()->>cliProcessor!MossCLI: "cliProcessor!MossCLI(args)"
  cliProcessor!MossCLI-->>MossCLI.construct(): "processor instance"
  MossCLI.construct()->>Command Instances: "addCommand!IndexCommand"
  MossCLI.construct()->>Command Instances: "addCommand!InfoCommand"
  MossCLI.construct()->>Command Instances: "addCommand!InspectCommand"
  MossCLI.construct()->>Command Instances: "addCommand!InstallCommand"
  MossCLI.construct()->>Command Instances: "addCommand!RemoveCommand"
  MossCLI.construct()->>Command Instances: "addCommand!SearchCommand"
  MossCLI.construct()->>Command Instances: "addCommand!ListCommand"
  Command Instances->>Command Instances: "list.addCommand!ListAvailableCommand"
  Command Instances->>Command Instances: "list.addCommand!ListInstalledCommand"
  MossCLI.construct()->>Command Instances: "addCommand!RemoteCommand"
  Command Instances->>Command Instances: "remotes.addCommand!RemoteAddCommand"
  Command Instances->>Command Instances: "remotes.addCommand!RemoteRemoveCommand"
  Command Instances->>Command Instances: "remotes.addCommand!RemoteListCommand"
  Command Instances->>Command Instances: "remotes.addCommand!RemoteUpdateCommand"
  MossCLI.construct()-->>main(): "processor"
  main()->>MossCLI.construct(): "process(args)"
```

**Sources:** [source/main.d32-44](../source/main.d#L32-L44) [source/moss/client/cli/package.d71-89](../source/moss/client/cli/package.d#L71-L89)

## Command Hierarchy

The moss CLI uses a hierarchical command structure with a root command and nested subcommands. The following diagram shows the complete command tree with their implementation structs and command aliases:

```mermaid
flowchart TD

ROOT["moss<br>(MossCLI)"]
INDEX["index<br>(IndexCommand)"]
INFO["info<br>(InfoCommand)"]
INSPECT["inspect<br>(InspectCommand)"]
INSTALL["install / it<br>(InstallCommand)"]
REMOVE["remove / rm<br>(RemoveCommand)"]
SEARCH["search / sr<br>(SearchCommand)"]
LIST["list<br>(ListCommand)"]
LIST_AVAIL["list available / la<br>(ListAvailableCommand)"]
LIST_INST["list installed / li<br>(ListInstalledCommand)"]
REMOTE["remote<br>(RemoteCommand)"]
REMOTE_ADD["remote add<br>(RemoteAddCommand)"]
REMOTE_REMOVE["remote remove<br>(RemoteRemoveCommand)"]
REMOTE_LIST["remote list<br>(RemoteListCommand)"]
REMOTE_UPDATE["remote update<br>(RemoteUpdateCommand)"]

ROOT --> INDEX
ROOT --> INFO
ROOT --> INSPECT
ROOT --> INSTALL
ROOT --> REMOVE
ROOT --> SEARCH
ROOT --> LIST
ROOT --> REMOTE
LIST --> LIST_AVAIL
LIST --> LIST_INST
REMOTE --> REMOTE_ADD
REMOTE --> REMOTE_REMOVE
REMOTE --> REMOTE_LIST
REMOTE --> REMOTE_UPDATE
```

**Sources:** [source/moss/client/cli/package.d74-88](../source/moss/client/cli/package.d#L74-L88)

## Global Options

The `MossCLI` root command defines three global options that apply to all subcommands:

| Option | Short | Long | Type | Default | Description |
| --- | --- | --- | --- | --- | --- |
| Debug | `-d` | `--debug` | `bool` | `false` | Enables trace-level logging via `globalLogLevel = LogLevel.trace` |
| Directory | `-D` | `--directory` | `string` | `"/"` | Sets the root directory for all operations |
| Yes All | `-y` | `--yes-all` | `bool` | `false` | Assumes yes for all confirmation prompts |

The `debugging` flag is checked by `initialiseClient()` in [source/moss/client/cli/package.d44-47](../source/moss/client/cli/package.d#L44-L47) to set the global log level. The `rootDirectory` is passed to `MossClient` constructor in [source/moss/client/cli/package.d50](../source/moss/client/cli/package.d#L50-L50) The `yesAll` flag is accessed by commands to skip confirmation prompts, as seen in [source/moss/client/cli/install.d117-124](../source/moss/client/cli/install.d#L117-L124)

**Sources:** [source/moss/client/cli/package.d94-107](../source/moss/client/cli/package.d#L94-L107) [source/moss/client/cli/package.d37-53](../source/moss/client/cli/package.d#L37-L53)

## Command Overview

The following table lists all available commands with their purpose and implementation:

| Command | Aliases | Purpose | Implementation |
| --- | --- | --- | --- |
| `index` | - | Build package index | `IndexCommand` |
| `info` | - | Show detailed package information | `InfoCommand` |
| `inspect` | - | Inspect .stone packages and index files | `InspectCommand` |
| `install` | `it` | Install packages | `InstallCommand` |
| `remove` | `rm` | Remove packages | `RemoveCommand` |
| `search` | `sr` | Search for packages | `SearchCommand` |
| `list available` | `la` | List available packages from remotes | `ListAvailableCommand` |
| `list installed` | `li` | List installed packages | `ListInstalledCommand` |
| `remote add` | - | Add a repository | `RemoteAddCommand` |
| `remote remove` | - | Remove a repository | `RemoteRemoveCommand` |
| `remote list` | - | List configured repositories | `RemoteListCommand` |
| `remote update` | - | Refresh repository indices | `RemoteUpdateCommand` |

**Sources:** [source/moss/client/cli/package.d74-88](../source/moss/client/cli/package.d#L74-L88)

## Command Pattern and Client Initialization

All moss commands follow a consistent pattern using the `BaseCommand` type and the `initialiseClient()` helper function. Each command struct embeds `BaseCommand` via `alias this`, inheriting common functionality.

```mermaid
flowchart TD

BC["BaseCommand<br>(from moss.core.cli)"]
CMD["Command Struct<br>(e.g., InstallCommand)"]
RUN["Command.run(argv)"]
INIT["initialiseClient(pt)"]
FIND["pt.findAncestor!MossCLI"]
CLIENT["new MossClient(rootDirectory)"]
DEBUG["debugging == true"]
LOG["globalLogLevel = LogLevel.trace"]
MOSSCLIENT["MossClient instance"]

CLIENT --> DEBUG

subgraph subGraph2 ["Client Setup"]
    DEBUG
    LOG
    MOSSCLIENT
    DEBUG --> LOG
    DEBUG --> MOSSCLIENT
    LOG --> MOSSCLIENT
end

subgraph subGraph1 ["Initialization Flow"]
    RUN
    INIT
    FIND
    CLIENT
    RUN --> INIT
    INIT --> FIND
    FIND --> CLIENT
end

subgraph subGraph0 ["Command Pattern"]
    BC
    CMD
    CMD --> BC
end
```

The `initialiseClient()` function defined in [source/moss/client/cli/package.d37-53](../source/moss/client/cli/package.d#L37-L53) performs the following steps:

1. Locates the root `MossCLI` command via `findAncestor!MossCLI`
2. Checks the `debugging` flag and sets `globalLogLevel` to `LogLevel.trace` if enabled
3. Constructs a new `MossClient` instance with the `rootDirectory` from global options
4. Returns the initialized client

Commands use this pattern consistently:

```
@CommandEntry() int run(ref string[] argv) @safe
{
    auto cl = initialiseClient(pt);
    scope (exit)
    {
        cl.close();
    }
    // Command-specific logic...
}
```

**Sources:** [source/moss/client/cli/package.d37-53](../source/moss/client/cli/package.d#L37-L53) [source/moss/client/cli/install.d45-52](../source/moss/client/cli/install.d#L45-L52) [source/moss/client/cli/info.d89-95](../source/moss/client/cli/info.d#L89-L95)

## Command Execution Flow

The following diagram shows how a command is executed from user input through to completion:

```mermaid
sequenceDiagram
  participant User
  participant main()
  participant MossCLI
  participant CLIProcessor
  participant Command.run()
  participant initialiseClient()
  participant MossClient

  User->>main(): "moss install package"
  main()->>main(): "configureLogger()"
  main()->>MossCLI: "construct(args)"
  MossCLI->>CLIProcessor: "cliProcessor!MossCLI(args)"
  MossCLI->>MossCLI: "register all commands"
  MossCLI-->>main(): "processor"
  main()->>CLIProcessor: "process(args)"
  CLIProcessor->>CLIProcessor: "parse 'install' command"
  CLIProcessor->>Command.run(): "InstallCommand.run(argv)"
  Command.run()->>initialiseClient(): "initialiseClient(pt)"
  initialiseClient()->>initialiseClient(): "findAncestor!MossCLI"
  initialiseClient()->>initialiseClient(): "check debugging flag"
  initialiseClient()->>MossClient: "new MossClient(rootDirectory)"
  MossClient-->>Command.run(): "client instance"
  Command.run()->>Command.run(): "execute command logic"
  Command.run()->>MossClient: "close()"
  Command.run()-->>CLIProcessor: "return code"
  CLIProcessor-->>main(): "return code"
  main()-->>User: "exit with return code"
```

**Sources:** [source/main.d32-44](../source/main.d#L32-L44) [source/moss/client/cli/package.d71-89](../source/moss/client/cli/package.d#L71-L89) [source/moss/client/cli/package.d37-53](../source/moss/client/cli/package.d#L37-L53)

## Command Categories

Commands are organized into functional categories:

### Package Management Commands

* **install**: Adds packages to the system (see [Package Installation](4.2-package-installation))
* **remove**: Removes packages from the system

### Information and Discovery Commands

* **info**: Displays detailed package metadata (see [Package Information and Search](4.3-package-information-and-search))
* **search**: Searches for packages by name, summary, or description (see [Package Information and Search](4.3-package-information-and-search))
* **list available**: Lists packages from configured repositories (see [Package Information and Search](4.3-package-information-and-search))
* **list installed**: Lists currently installed packages (see [Package Information and Search](4.3-package-information-and-search))

### Repository Management Commands

* **remote add/remove/list/update**: Manages repository configuration (see [Remote Repository Management](4.4-remote-repository-management))

### Inspection Commands

* **inspect**: Examines .stone packages and index files (see [Package Inspection](4.5-package-inspection))
* **index**: Builds package indices from collections

**Sources:** [source/moss/client/cli/package.d74-88](../source/moss/client/cli/package.d#L74-L88)

## BaseCommand Integration

All commands inherit from `BaseCommand` through the pattern:

```
struct SomeCommand
{
    BaseCommand pt;
    alias pt this;

    @CommandEntry() int run(ref string[] argv) @safe
    {
        // Implementation
    }
}
```

This provides:

* Access to `findAncestor!T` for locating parent commands in the hierarchy
* Integration with the `@CommandName`, `@CommandAlias`, `@CommandUsage`, and `@CommandHelp` attributes
* Automatic parsing of `@Option` decorated fields
* Consistent command lifecycle management

The `pt` field name is used consistently across all command implementations in the codebase.

**Sources:** [source/moss/client/cli/install.d39-40](../source/moss/client/cli/install.d#L39-L40) [source/moss/client/cli/info.d86-87](../source/moss/client/cli/info.d#L86-L87) [source/moss/client/cli/search.d45-46](../source/moss/client/cli/search.d#L45-L46)