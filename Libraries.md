This page outlines the general documentation for all modules in the heimdall-rs toolkit.

## Libraries

### Decompile
This module converts raw contract bytecode into solidity code and it's corresponding ABI.

Usage:
```rust
use crate::heimdall::decompile::DecompileBuilder;
const BYTECODE: &'static str = "7312/* snip */04ad";

DecompileBuilder::new(BYTECODE).decompile();
```

#### Options
The same options apply to the library as methods:

| Method                  | Description                                                         |
| ----------------------- | ------------------------------------------------------------------- |
| `.default(bool)`        | When prompted, always select the default value                      |
| `.output(String)`       | The output directory for decompiled files                           |
| `.rpc(String)`          | The RPC provider to use when connecting to an RPC node              |
| `.skip_resolving(bool)` | Whether to skip resolving function selectors                        |
| `.include_sol(bool)`    | Whether to include decompiled solidity code in the output           |
| `.include_yul(bool)`    | Whether to include decompiled yul code in the output                |
| `.verbosity(u8)`        | The higher the number, the more verbose the output.                 |

#### Example:
An example using all available options:

```rust
use crate::heimdall::decompile::DecompileBuilder;
const BYTECODE: &'static str = "7312/* snip */04ad";

DecompileBuilder::new(BYTECODE)
    .default(false)
    .include_sol(false)
    .output("my_contract_dir")
    .rpc("https://127.0.0.1:8545")
    .skip_resolving(true)
    .verbosity(5)
    .decompile();
```

### CFG
This module generates a control-flow graph for a given contract's bytecode.

Usage:
```rust
use crate::heimdall::cfg::CFGBuilder;
const BYTECODE: &'static str = "7312/* snip */04ad";

CFGBuilder::new(BYTECODE).generate();
```

#### Options
The same options apply to the library as methods:

| Method                  | Description                                                           |
| ----------------------- | --------------------------------------------------------------------- |
| `.default(bool)`        | When prompted, always select the default value                        |
| `.output(String)`       | The output directory for generated  files                             |
| `.rpc(String)`          | The RPC provider to use when connecting to an RPC node                |
| `.verbosity(u8)`        | The higher the number, the more verbose the output.                   |
| `.format(String)`       | The format to additionally generate to. (e.g. svg, png, pdf)          |
| `.color_edges(bool)`    | Whether to color the edges of the graph based on the JUMPI condition. |

#### Example:
An example using all available options:

```rust
use crate::heimdall::cfg::CFGBuilder;

const SOURCE: &'static str = "7312/* snip */04ad";
CFGBuilder::new(SOURCE)
    .default(false)
    .output("my_contract_dir")
    .rpc("https://127.0.0.1:8545")
    .format("svg")
    .verbosity(4)
    .color_edges(true)
    .generate();
```

### Decode
This module decodes arbitrary calldata without the need for a contract's ABI.

Usage:
```rust
use crate::heimdall::decode::decode_calldata;

const CALLDATA: &'static str = "0xd57e/* snip */2867"

let potential_matches: Option<Vec<ResolvedFunction>> = decode_calldata(CALLDATA.to_string());
```


### Snapshot
This module allows users to quickly generate an overview of a contract's bytecode, without the need for the contract's source code.

Usage:
```rust
use crate::heimdall::snapshot::SnapshotBuilder;
const BYTECODE: &'static str = "7312/* snip */04ad";

SnapshotBuilder::new(BYTECODE).snapshot();
```

#### Options
The same options apply to the library as methods:

| Method                  | Description                                                         |
| ----------------------- | ------------------------------------------------------------------- |
| `.default(bool)`        | When prompted, always select the default value                      |
| `.output(String)`       | The output directory for snapshotted files                          |
| `.rpc(String)`          | The RPC provider to use when connecting to an RPC node              |
| `.skip_resolving(bool)` | Whether to skip resolving function selectors                        |
| `.no_tui(bool)`         | Whether to skip opening the TUI                                     |
| `.verbosity(u8)`        | The higher the number, the more verbose the output.                 |

#### Example:
An example using all available options:

```rust
use crate::heimdall::snapshot::SnapshotBuilder;
const BYTECODE: &'static str = "7312/* snip */04ad";

SnapshotBuilder::new(BYTECODE)
    .default(false)
    .output("my_contract_dir")
    .rpc("https://127.0.0.1:8545")
    .skip_resolving(true)
    .verbosity(5)
    .no_tui(true)
    .snapshot();
```
