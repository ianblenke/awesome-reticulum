# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is `awesome-reticulum`, a curated "awesome list" of projects, tools, hardware, and resources for [Reticulum](https://reticulum.network/) (RNS) — a cryptography-based networking stack for building resilient mesh/off-grid networks over LoRa, packet radio, WiFi, I2P, and other transports. The entire deliverable is a single file, `README.md`; there is no source code, build system, test suite, or CI in this repo.

## Working in this repo

There are no build/lint/test commands — the only artifact is `README.md`, edited directly.

When adding or changing entries, preserve the existing conventions in `README.md`:

- **Format**: `` - [Name](url) - Short, factual description. `` — one line per entry.
- **Ordering**: entries within a section are alphabetical.
- **Sectioning**: each `##` section groups projects by function (e.g. messaging clients, hardware/firmware, network transports, bots), not by author or repo host. Pick the single best-fit section for a new entry rather than creating a new section for one item.
- **Table of Contents**: `README.md` has a manual TOC near the top with anchor links to each `##` section. If you add, rename, or remove a section heading, update the TOC to match. GitHub's auto-generated anchors lowercase the heading, strip punctuation (commas, `&`), and turn spaces into hyphens — an `&` between two spaces collapses to a double hyphen (e.g. `## Voice & Telephony` → `#voice--telephony`). Match this exactly or the TOC link will 404 on GitHub's rendered page.
- **Link hygiene**: before adding a URL, verify it actually resolves (e.g. `curl -s -o /dev/null -w "%{http_code}" -L <url>`) — dead links are the main failure mode for a list like this.
- **Scope**: only include projects directly related to Reticulum/RNS, LXMF, LXST, RNode, or something built on top of them — not general mesh-networking or radio projects unless they specifically integrate with Reticulum.

## Sources used to build the list

When researching new entries, the highest-signal sources are:
- The official "Programs Using Reticulum" page: https://reticulum.network/manual/software.html
- The community-maintained wiki page: https://github.com/markqvist/Reticulum/wiki/Awesome-Reticulum
- The sibling curated list: https://github.com/lorien/awesome-reticulum
- GitHub topic search: https://github.com/topics/reticulum
- The upstream repo's Discussions tab (community showcases new projects there): https://github.com/markqvist/Reticulum/discussions

Cross-check new candidates against these before adding, to avoid duplicating or missing something already known to the ecosystem.
