This page contains the future roadmap and vision I have for heimdall-rs.

## Planned Modules
- [ ] `monitor` module enabling advanced mempool monitoring, allowing for cURL triggers.
- [ ] `snapshot` module to infer function information from bytecode, such as access control, storage usage, event emissions, gas metrics, etc.


## Planned Improvements
- [ ] Allow for recursive/multicall decoding. ([#88](https://github.com/Jon-Becker/heimdall-rs/issues/88))
- [ ] Clean up commonly used code and move to `heimdall-common`
- [ ] Support for vyper dispatcher in `decompile` and `cfg` modules
- [ ] AI powered code cleanup / commenting for `decompile` module
- [ ] Recursive / multicall calldata decoding


## Completed
- [x] Include storage declaration in decompiled output with `--include-sol` ([#85](https://github.com/Jon-Becker/heimdall-rs/issues/85))