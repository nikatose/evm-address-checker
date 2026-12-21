# 🔎 EVM Address Checker

A simple browser-based validator for Ethereum and EVM-compatible blockchain addresses.

## 🚀 Live Demo

[Open EVM Address Checker](https://nikatose.github.io/evm-address-checker/)

## ✨ Features

- Validate EVM address format
- Detect lowercase, uppercase, and mixed-case addresses
- Copy an address after it passes the format check
- Works with Ethereum-compatible addresses
- No wallet connection required
- No API keys
- No backend or data storage
- Runs entirely in the browser

## 🧠 What It Checks

The tool verifies that an address:
- Starts with `0x`
- Contains exactly 40 hexadecimal characters
- Uses a valid EVM address format

The format check does not verify the EIP-55 checksum or confirm that an address belongs to an active wallet.

## 🛣️ Roadmap

- [ ] EIP-55 checksum verification
- [ ] ENS support
- [ ] Chain detection
- [x] Address copy button
- [ ] QR code generation
- [ ] Dark/light theme

## 🛠️ Built With

- HTML
- CSS
- JavaScript

## 📄 License

MIT License
