# Reloc v1.0.7 personal build

This repository contains build automation for the public upstream source at
https://github.com/Reukix/Reloc, pinned to commit
`31d43fbf108f0202c2188f699c5fa0e3b0a8bd67` (v1.0.7).

The macOS workflow compiles the unmodified upstream Xcode project for a physical
iPhone, checks the application version and arm64 architecture, and exports an
unsigned IPA with a SHA-256 checksum and compiler log.

The resulting IPA must be signed with your own Apple account before installation.
No Apple account details, phone pairing records, or MFi credentials belong in this
repository. No MFi credentials are included: upstream requires valid MFi-v3
credentials for location injection, and its source refuses to start a location
session when these credentials are unavailable.

Upstream source license: AGPL-3.0-only. See the upstream repository for its full
license and original author attribution.

