# Awesome Reticulum [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of projects, tools, hardware, and resources for [Reticulum](https://reticulum.network/) — the cryptography-based networking stack for building unstoppable, resilient networks over LoRa, packet radio, WiFi, I2P, serial links, and everything in between.

Reticulum (RNS) is a from-scratch networking stack that provides encrypted, self-configuring, multi-hop routing over almost any transport medium, without relying on IP or centralized infrastructure. It runs entirely in userland on top of Python 3, and forms the foundation for an entire ecosystem of off-grid messaging, chat, voice, file-sharing, and mesh-networking applications.

Contributions welcome — see [Contributing](#contributing).

## Contents

- [Core](#core)
- [Alternative & Embedded Implementations](#alternative--embedded-implementations)
- [Application Protocols](#application-protocols)
- [Messaging & Chat Clients](#messaging--chat-clients)
- [Voice & Telephony](#voice--telephony)
- [NomadNet, Micron & Page Browsing](#nomadnet-micron--page-browsing)
- [Bots & Automation](#bots--automation)
- [Network Interfaces & Transports](#network-interfaces--transports)
- [Hardware & Firmware](#hardware--firmware)
- [Gateways & Turnkey Devices](#gateways--turnkey-devices)
- [Command-Line Tools & Utilities](#command-line-tools--utilities)
- [Monitoring, Planning & Network Tools](#monitoring-planning--network-tools)
- [Libraries & Dependencies](#libraries--dependencies)
- [Documentation & Learning](#documentation--learning)
- [Community & Discussion](#community--discussion)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Core

- [markqvist/Reticulum](https://github.com/markqvist/Reticulum) - The reference implementation of the Reticulum Network Stack (RNS), written in Python. Provides coordination-less, globally unique addressing, self-configuring multi-hop routing, and end-to-end encryption over heterogeneous carriers. Ships with `rnsd`, `rnstatus`, `rnpath`, `rnprobe`, `rncp`, `rnid`, `rnx`, `rngit`, and `git-remote-rns`.
- [Reticulum on PyPI](https://pypi.org/project/rns/) - Official package (`pip install rns`) for installing Reticulum and its bundled utilities.

## Alternative & Embedded Implementations

Non-Python and embedded/microcontroller implementations of the Reticulum protocol.

- [Quad4-Software/Reticulum-Go](https://github.com/Quad4-Software/Reticulum-Go) - A high-performance, secure implementation of RNS written in Go.
- [BeechatNetworkSystemsLtd/Reticulum-rs](https://github.com/BeechatNetworkSystemsLtd/Reticulum-rs) - A Reticulum Network Stack implementation written in Rust.
- [attermann/microReticulum](https://github.com/attermann/microReticulum) - A port of RNS to C++, targeting 32-bit and better microcontrollers.
- [ion232/reticulum-zig](https://github.com/ion232/reticulum-zig) - An implementation of Reticulum in Zig, targeting operating systems and embedded devices.
- [sergst83/reticulum-network-stack](https://github.com/sergst83/reticulum-network-stack) - A Java implementation of the Reticulum Network Stack.
- [int32/reticulum_ex](https://codeberg.org/int32/reticulum_ex) - A work-in-progress Elixir implementation of Reticulum.
- [0xSeren/RTReticulum](https://github.com/0xSeren/RTReticulum) - A port of Reticulum for resource-constrained embedded microcontrollers.

## Application Protocols

Protocols built on top of RNS that provide messaging, voice, and chat semantics.

- [markqvist/LXMF](https://github.com/markqvist/LXMF) - A universal, distributed, and secure messaging protocol for Reticulum, offering zero-configuration routing, end-to-end encryption, and forward secrecy over any medium RNS supports.
- [markqvist/LXST](https://github.com/markqvist/LXST) - A real-time streaming format and framework for audio/voice and signals transport over Reticulum, designed for minimal bandwidth usage. Includes `rnphone`, a command-line telephone utility.
- [kc1awv/rrcd](https://github.com/kc1awv/rrcd) - Reference server/hub daemon for Reticulum Relay Chat (RRC), a lightweight, IRC-like live chat protocol for Reticulum that doesn't rely on message-history databases. See also the [RRC project site](https://rrc.kc1awv.net/).

## Messaging & Chat Clients

End-user applications for sending messages, chatting, and communicating over Reticulum/LXMF networks.

- [markqvist/Sideband](https://github.com/markqvist/Sideband) - An extensible LXMF messaging and LXST telephony client, situational-awareness tracker, and remote control/monitoring system for Android, Linux, macOS, and Windows. See also [unsigned.io/sideband](https://unsigned.io/sideband/).
- [markqvist/NomadNet](https://github.com/markqvist/NomadNet) - A terminal-based, off-grid, encrypted and resilient mesh communications platform with messaging, file sharing, a text-based page browser, and the ability to host Propagation Nodes.
- [liamcottle/reticulum-meshchat](https://github.com/liamcottle/reticulum-meshchat) - A simple, web-UI-based mesh communications app powered by RNS that interoperates with Sideband and NomadNet.
- [Quad4-Software/MeshChatX](https://github.com/Quad4-Software/MeshChatX) - An extensively modified, feature-rich fork of MeshChat with a modern UI, integrated maps, and expanded tooling for Reticulum, LXMF, and LXST.
- [kc1awv/lxst_phone](https://github.com/kc1awv/lxst_phone) - A cross-platform, peer-to-peer voice calling desktop application built on LXST, with SAS verification and contact management.
- [fr33n0w/lxmf-cli](https://github.com/fr33n0w/lxmf-cli) - A feature-rich, terminal-based LXMF messaging client with an extensible plugin architecture.
- [torlando-tech/columba](https://github.com/torlando-tech/columba) - An Android messaging app for the Reticulum network that communicates over Bluetooth LE.
- [jardous/meshchat](https://github.com/jardous/meshchat) - Two lightweight chat console applications for Reticulum and LXMF.
- [Colorado-Mesh/mesh-client](https://github.com/Colorado-Mesh/mesh-client) - A cross-platform desktop client that talks to Reticulum, Meshtastic, and MeshCore networks.
- [anonmesh/mobile_app](https://github.com/anonmesh/mobile_app) - A messaging and off-grid transactions (Solana) mobile app for iOS/Android built on Reticulum.

## Voice & Telephony

- [markqvist/LXST](https://github.com/markqvist/LXST) - Real-time audio/voice streaming protocol and framework, including the `rnphone` CLI telephone utility with support for hardware keypads and LCDs.
- [kc1awv/lxst_phone](https://github.com/kc1awv/lxst_phone) - Cross-platform desktop app for LXST voice calls.
- [markqvist/Sideband](https://github.com/markqvist/Sideband) - Also supports voice messaging and real-time voice calls via LXST.

## NomadNet, Micron & Page Browsing

Tools for building, browsing, and serving NomadNet "pages" written in the lightweight Micron (`.mu`) markup format.

- [Quad4-Software/rns-page-node](https://github.com/Quad4-Software/rns-page-node) - A simplified tool for serving pages and files to NomadNet-compatible clients.
- [fr33n0w/rBrowser](https://github.com/fr33n0w/rBrowser) - A modern, web-based browser for exploring NomadNet nodes, with automatic node discovery.
- [rek2/Micron-Navigator](https://git.sr.ht/~rek2/Micron-Navigator) - A terminal TUI browser for NomadNet with vim-style keybindings.
- [RFnexus/Retipedia](https://github.com/RFnexus/Retipedia) - Serves Wikipedia (or any `.zim` file) as browsable pages to NomadNet clients.
- [RFnexus/micron-parser-js](https://github.com/RFnexus/micron-parser-js) - A JavaScript parser for the Micron markup language, used by web-based NomadNet browsers.
- [fr33n0w/micron-composer](https://github.com/fr33n0w/micron-composer) - A WYSIWYG editor for creating NomadNet-ready `.mu` pages.
- [randogoth/micron-blog](https://codeberg.org/randogoth/micron-blog) - A Pelican plugin for publishing static blogs in Micron markup format.
- [randogoth/md2txt](https://codeberg.org/randogoth/md2txt) - Converts Markdown into various text formats, including Micron/NomadNet.
- [fr33n0w/thechatroom](https://github.com/fr33n0w/thechatroom) - An IRC-style chat room application served as a NomadNet node.
- [gralexey/lxmf-quick-chat](https://github.com/gralexey/lxmf-quick-chat) - A lightweight chat script for NomadNet nodes.
- [AutumnSpark1226/nomadForum](https://github.com/AutumnSpark1226/nomadForum) - A forum application for NomadNetwork.
- [voidw0rks/nomad-pages](https://codeberg.org/voidw0rks/nomad-pages) - A simple page server for NomadNet.
- [iz0kew/camera-ascii-nomadnet](https://github.com/iz0kew/camera-ascii-nomadnet) - Serves an ONVIF/RTSP camera snapshot as ASCII art on a NomadNet page.
- [SebastianObi/NomadNet-Pages](https://github.com/SebastianObi/NomadNet-Pages) - Example pages and programs for a NomadNet node server.
- [kc1awv/RetiBBS](https://github.com/kc1awv/RetiBBS) - A bulletin board system (BBS) implementation for Reticulum networks.

## Bots & Automation

- [Quad4-Software/LXMFy](https://github.com/Quad4-Software/LXMFy) - An extensible bot-creation framework for LXMF, with CLI tooling, scheduling, spam protection, and example bots (including Home Assistant and LLM integrations). See [lxmfy.quad4.io](https://lxmfy.quad4.io/).
- [randogoth/lxmf-bot](https://codeberg.org/randogoth/lxmf-bot) - A Python class for building Telethon-style chatbots for LXMF.
- [lxmfy/ollama-bot](https://lavaforge.org/lxmfy/ollama-bot) - An LXMFy-based bot for chatting with local Ollama LLMs over Reticulum.
- [apolosan/rns_hermes_endpoint](https://github.com/apolosan/rns_hermes_endpoint) - An LXMF bridge that forwards messages to a Hermes Agent, enabling off-grid AI assistants.

## Network Interfaces & Transports

Interface modules and guides for carrying Reticulum traffic over unusual or specialized transport media.

- [torlando-tech/ble-reticulum](https://github.com/torlando-tech/ble-reticulum) - A Bluetooth Low Energy (BLE) interface for RNS, enabling mesh networking over BLE without extra hardware on Linux.
- [Quad4-Software/RNS-over-HTTP](https://github.com/Quad4-Software/RNS-over-HTTP) - An HTTP interface for RNS that tunnels traffic over HTTP/S POST requests.
- [matvik22000/rns-over-icmp](https://github.com/matvik22000/rns-over-icmp) - Uses ICMP ping packets as a transport layer for Reticulum via `PipeInterface`.
- [RNS over DNS (Iodine guide)](https://github.com/markqvist/Reticulum/discussions/1002) - A community guide for tunneling Reticulum over DNS using the Iodine tunneling server.
- [RFnexus/reticulum-over-hf](https://github.com/RFnexus/reticulum-over-hf) - Resources and configuration guides for running Reticulum over HF radio.
- [LFManifesto/ReticulumHF](https://github.com/LFManifesto/ReticulumHF) - Encrypted communication over HF radio using RNS and the FreeDV digital voice/data modes.
- [RFnexus/FreeDVInterface](https://github.com/RFnexus/FreeDVInterface) - A plug-and-play sound-modem interface for HF radios using the FreeDV API.
- [RFnexus/modem73](https://github.com/RFnexus/modem73) - A KISS TNC / OFDM modem frontend for integrating with Reticulum.
- [R2AirVlad/Reticulum-Network-Over-Icom-D-star-Transceivers](https://github.com/R2AirVlad/Reticulum-Network-Over-Icom-D-star-Transceivers) - A custom RNS interface for D-STAR-compatible transceivers.
- [BeechatNetworkSystemsLtd/rns-tun-rs](https://github.com/BeechatNetworkSystemsLtd/rns-tun-rs) - A Reticulum TUN adapter for routing IP traffic over an RNS mesh.
- [BeechatNetworkSystemsLtd/rns-vpn-rs](https://github.com/BeechatNetworkSystemsLtd/rns-vpn-rs) - A library and application implementing a VPN client over the Reticulum mesh network.
- [BeechatNetworkSystemsLtd/rns-mavlink-rs](https://github.com/BeechatNetworkSystemsLtd/rns-mavlink-rs) - Bridges a flight controller's MAVLink telemetry to QGroundControl over an RNS mesh.
- [cubeos-app/meshsat](https://github.com/cubeos-app/meshsat) - A gateway carrying RNS traffic over diverse bearers, including LoRa, satellite, and SMS.
- [acehoss/rnsh](https://github.com/acehoss/rnsh) - Establishes fully interactive remote shell sessions over Reticulum, with a line-interactive mode for extremely bandwidth-limited links.

## Hardware & Firmware

- [RNode](https://unsigned.io/rnode/) - An open-source LoRa-based radio interface designed specifically for use with Reticulum.
- [liberatedsystems/RNode_Firmware_CE](https://github.com/liberatedsystems/RNode_Firmware_CE) - The actively maintained community-edition fork of the RNode firmware.
- [markqvist/RNode_Firmware](https://github.com/markqvist/RNode_Firmware) - The original reference firmware for RNode devices.
- [liamcottle/rnode-flasher](https://github.com/liamcottle/rnode-flasher) - A web-based firmware flasher for RNode devices, no local toolchain required.
- [markqvist/LoRaMon](https://github.com/markqvist/LoRaMon) - A utility for sniffing LoRa network traffic using an RNode.
- [randogoth/lora-transmit](https://codeberg.org/randogoth/lora-transmit) - A simple command-line raw LoRa packet transmitter for RNode.
- [weltamdraht/ReticulumRasPiRelaySwitch](https://github.com/weltamdraht/ReticulumRasPiRelaySwitch) - Switches electrical equipment via LXMF commands received over Reticulum.

## Gateways & Turnkey Devices

Pre-configured images, standalone gateways, and OS-level packaging for running Reticulum on dedicated hardware.

- [DanBeard/RETCON](https://github.com/DanBeard/RETCON) - Quickly creates pre-configured Raspberry Pi images for a Reticulum mesh network node.
- [strijar/RNS-Gate](https://github.com/strijar/RNS-Gate) - A standalone hardware device providing access to and routing within an RNS network.
- [gretel/reticulum-openwrt](https://github.com/gretel/reticulum-openwrt) - A workflow for cross-compiling Reticulum packages for OpenWrt routers.
- [e2ret/NOEMA-RNSGate-Lite](https://github.com/e2ret/NOEMA-RNSGate-Lite) - A Reticulum mesh gateway combining LoRa (RNode) with an LXMF↔MQTT bridge.
- [e2ret/NOEMA-RNSGate-FULL](https://github.com/e2ret/NOEMA-RNSGate-FULL) - A full-featured gateway integrating the RNS stack, RNode, an MQTT bridge, I2P, and NomadNet.

## Command-Line Tools & Utilities

- `rnsd`, `rnstatus`, `rnpath`, `rnprobe`, `rncp`, `rnid`, `rnx`, `rngit`, `git-remote-rns` - Bundled with [markqvist/Reticulum](https://github.com/markqvist/Reticulum): a system daemon, interface/status inspector, path lookup tool, connectivity diagnostics, file-transfer tool, identity/encryption utility, remote command executor, a Git-over-Reticulum server, and a Git remote helper, respectively.
- [SebastianObi/RNS-Tools](https://github.com/SebastianObi/RNS-Tools) - A collection of small programs and tools built on the Reticulum Network Stack.
- [SebastianObi/LXMF-Tools](https://github.com/SebastianObi/LXMF-Tools) - A collection of small programs built on the LXMF messaging protocol.
- [antlas0/rns_tools](https://github.com/antlas0/rns_tools) - A small set of tools for exploring and interacting with the Reticulum stack.
- [CyberKiska/lxmf-vanity-address-generator-py](https://github.com/CyberKiska/lxmf-vanity-address-generator-py) - A CLI tool for generating vanity LXMF addresses.
- [RNS FileSync](https://git.quad4.io/RNS-Things/RNS-Filesync) - Automatic, serverless file synchronization between devices over Reticulum.

## Monitoring, Planning & Network Tools

- [lbatalha/rnmon](https://github.com/lbatalha/rnmon) - A monitoring daemon that pushes Reticulum application metrics to InfluxDB.
- [0xSeren/Reticulum-Network-Planner](https://github.com/0xSeren/Reticulum-Network-Planner) - Computes ideal LoRa node placement based on geographical data.
- [directory.rns.recipes](https://directory.rns.recipes/) - A community-run directory of publicly reachable Reticulum entry points (propagation nodes, etc.).
- [Fallback Atlas Mesh Compare](https://fallbackatlas.com/mesh-compare/) - Comparison of Reticulum, Meshtastic and MeshCore covering routing, transports, encryption and power draw.
- [rmap.world](https://rmap.world) - A community-run site for discovering and sharing Reticulum interface definitions and node locations.
- [Community Node List (wiki)](https://github.com/markqvist/Reticulum/wiki/Community-Node-List) - A wiki-maintained list of publicly available community Reticulum nodes and interfaces.

## Libraries & Dependencies

Core libraries the Reticulum ecosystem is built on or commonly integrates with.

- [pyca/cryptography](https://github.com/pyca/cryptography) - Cryptographic primitives library used by RNS.
- [pyserial/pyserial](https://github.com/pyserial/pyserial) - Serial-port communication library, used for interfacing with RNode and other serial devices.
- [warner/python-pure25519](https://github.com/warner/python-pure25519) - Pure-Python Curve25519 implementation, used as a fallback cryptographic backend.
- [vsergeev/u-msgpack-python](https://github.com/vsergeev/u-msgpack-python) - Pure-Python MessagePack implementation used for wire serialization.
- [DiffSK/configobj](https://github.com/DiffSK/configobj) - Configuration file parser used for RNS/NomadNet config files.
- [pydron/ifaddr](https://github.com/pydron/ifaddr) - Cross-platform network interface enumeration library.
- [l-n-s/i2plib](https://github.com/l-n-s/i2plib) - Python library for I2P integration (used by the RNS I2P interface).

## Documentation & Learning

- [Reticulum Manual](https://markqvist.github.io/Reticulum/manual/) - The official, comprehensive documentation, also available as downloadable PDF/EPUB.
- [Getting Started Fast](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html) - A quickstart guide for installing and configuring Reticulum.
- [Code Examples](https://reticulum.network/manual/examples.html) - Official example programs demonstrating the RNS API.
- [Programs Using Reticulum](https://reticulum.network/manual/software.html) - The official, maintained list of software built on top of RNS.
- [Frequently Asked Questions (wiki)](https://github.com/markqvist/Reticulum/wiki/Frequently-Asked-Questions) - Answers to common questions about Reticulum's design and use.
- [Reticulum Wiki](https://github.com/markqvist/Reticulum/wiki) - Community-maintained wiki, including the "Zen of Reticulum" philosophy notes and the Awesome Reticulum project index.
- [reticulum.network](https://reticulum.network/) - The project's official website.

## Community & Discussion

- [GitHub Discussions](https://github.com/markqvist/Reticulum/discussions) - The primary venue for technical Q&A, guides, and announcements.
- [rns.recipes](https://rns.recipes/) - An independent community forum for Reticulum discussions.
- [Reticulum on Zulip](https://reticulum.zulipchat.com) - Community discussion on Zulip.
- [#rns-space:matrix.org](https://matrix.to/#/#rns-space:matrix.org) - A Matrix space for real-time Reticulum discussion.
- [r/reticulum](https://www.reddit.com/r/reticulum/) - Subreddit for news and discussion about the Reticulum network.

## Related Awesome Lists

- [lorien/awesome-reticulum](https://github.com/lorien/awesome-reticulum) ([site](https://awesome-reticulum.net/)) - Another actively maintained curated list of Reticulum projects; several entries above were cross-referenced against it and the official docs.

## Contributing

Contributions are welcome! If you know of a project, tool, or resource that belongs here:

1. Make sure it's directly related to Reticulum, LXMF, LXST, RNode, or a project built on top of them.
2. Add it to the most relevant section, in alphabetical order, using the format: `` [Name](url) - Short, factual description. ``
3. Open a pull request.

Please avoid duplicate entries and check that links are live before submitting.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/) - This list is public domain. Linked projects retain their own individual licenses.
