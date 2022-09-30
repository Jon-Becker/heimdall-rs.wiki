This page shows you what is possible with some of the tools heimdall-rs offers.

# Modules

## Decode

### Decoding a Token Transfer

The decode module allows you to decode transactions without the need for an ABI. Let's use it to decode a token transfer.
```bash
$ heimdall decode 0x407f778608b8cef83a7f40f60c3433c67620997f2f27b4193d8bbb46d6ebaf5b -vvv
```
![image](https://user-images.githubusercontent.com/64037729/193166323-11dfebdc-65eb-4a59-898f-3bfff1ffdc04.png)


### Decoding a Seaport Transaction
Seaport is an incredible complex protocol, yet heimdall-rs handles decoding many of its transactions beautifully:

```bash
$ heimdall decode 0xa6b45854e7d112ae902e1b1b3ec6dbc46bc625bbc88ce95d54dba62656ad649e -d
```

![image](https://user-images.githubusercontent.com/64037729/193145773-1dc6e139-f463-40c4-88a7-9d2a6896b513.png)
