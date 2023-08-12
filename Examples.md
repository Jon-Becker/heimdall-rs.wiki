This page shows you what is possible with some of the tools heimdall-rs offers.

# Modules

## Decompile

<details>
    <summary><b>Generating Contract ABI</b></summary>

The decompile module allows you to generate the contract ABI for events, functions, and errors it discovers. Eventually, this module will support generating solidity from bytecode.

```bash
heimdall decompile 0x1bf797219482a29013d804ad96d1c6f84fba4c45 -vvv
```
![image](https://user-images.githubusercontent.com/64037729/193167090-c724e0e9-fbe2-44dc-851a-5557e99cb288.png)
</details>
<details>
    <summary><b>Generating Contract Solidity</b></summary>

The decompile module also allows you to generate a rough view of the solidity code that the contract was compiled with. As this is not a straightforward problem, some of the solidity might not make sense.

```bash
heimdall decompile 0x1bf797219482a29013d804ad96d1c6f84fba4c45 -vvv -d --include-sol --skip-resolving
```
![image](https://user-images.githubusercontent.com/64037729/207104237-02607e33-376c-40d1-a701-15cf95629d14.png)
</details>

## Decode

<details>
    <summary><b>Decoding a Token Transfer</b></summary>

The decode module allows you to decode transactions without the need for an ABI. Let's use it to decode a token transfer.

```bash
heimdall decode 0x407f778608b8cef83a7f40f60c3433c67620997f2f27b4193d8bbb46d6ebaf5b -vvv
```
![image](https://user-images.githubusercontent.com/64037729/193166323-11dfebdc-65eb-4a59-898f-3bfff1ffdc04.png)
</details>

<details>
    <summary><b>Decoding a Seaport Transaction</b></summary>

Seaport is an incredible complex protocol, yet heimdall-rs handles decoding many of its transactions beautifully:

```bash
heimdall decode 0xa6b45854e7d112ae902e1b1b3ec6dbc46bc625bbc88ce95d54dba62656ad649e -d
```

![image](https://user-images.githubusercontent.com/64037729/193145773-1dc6e139-f463-40c4-88a7-9d2a6896b513.png)
</details>

## CFG

<details>
    <summary><b>Generating A Dot File</b></summary>

The CFG Module generates the control-flow graph of a contract's bytecode using [graphviz](https://graphviz.org/)'s dot files. These files can be visualized by VSCode, or even converted to PNGs using external tools.

```bash
heimdall cfg 0x1bf797219482a29013d804ad96d1c6f84fba4c45 -vvv
```

<img width="1201" alt="image" src="https://user-images.githubusercontent.com/64037729/216194040-e2a44b19-a227-4821-9bb1-2606f500c28e.png">

If you inspect the generated .dot file, you get the following:

<img width="1250" alt="image" src="https://user-images.githubusercontent.com/64037729/216194200-29c62c43-bb7e-401b-9010-471e1a96cee1.png">
</details>

<details>
    <summary><b>Generating an SVG File</b></summary>
    
You can also generate an SVG file using `--format svg`. This is useful if you want to view the CFG in a browser.


```bash
heimdall cfg 0x1bf797219482a29013d804ad96d1c6f84fba4c45 -vvv --format svg
```

<img width="1196" alt="image" src="https://user-images.githubusercontent.com/64037729/216195521-2c288e70-3526-4e28-8beb-3c979584b162.png">

<br />
<details>
  <summary>Full Generated SVG</summary>
  <img src="https://user-images.githubusercontent.com/64037729/216196240-9b0f5110-862f-47cc-9b0a-2be1f86e82bd.svg">
</details>

</details>

## Dump

<details>
    <summary><b>Dumping the WETH contract</b></summary>

This dump module will fetch all storage slots and values within an EVM smart contract. You can also specify a range of blocks to fetch storage for, which helps narrow down your scope for frequently-used contracts.


```bash
heimdall dump 0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2 -vvv --threads 20 --from-block 15000000 --to-block 15000100
```

This will open a TUI that looks something like:

<img width="1440" alt="image" src="https://github.com/Jon-Becker/heimdall-rs/assets/64037729/f8549cbe-3c9e-401c-ac91-1b1b3ea03b7a">

You can type `:q` to quit the TUI or `:h` for the help menu. 

This command will also generate a CSV of the contract's storage:

<img width="841" alt="image" src="https://github.com/Jon-Becker/heimdall-rs/assets/64037729/7af5a353-e652-4653-8927-b4afb95b99a1">

</details>

## Snapshot

<details>
    <summary><b>Snapshotting the WETH contract</b></summary>

This module allows users to quickly generate an overview of a contract's bytecode, without the need for the contract's source code.

```bash
heimdall snapshot 0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2 -d -vvv
```

This will open a TUI that looks something like:

<img width="960" alt="heimdall-0 5 0-1" src="https://github.com/Jon-Becker/heimdall-rs/assets/64037729/fd31174b-80ef-4af9-bef8-92cf9d026bc0">

You can type `:q` to quit the TUI.

This command will also generate a CSV of the contract's snapshot for ease-of-use:

<img width="960" alt="heimdall-0 5 0-2" src="https://github.com/Jon-Becker/heimdall-rs/assets/64037729/d2384dfe-42d9-4be8-a274-6875224101de">

</details>