# OSCP Armory

This repository is the signed catalog for my Sliver extensions. Its `armory.json` lists packages released from separate repositories, following the layout of the official [Sliver Armory](https://github.com/sliverarmory/armory).

## Install

```text
armory add oscp-armory --url https://api.github.com/repos/dimasma0305/oscp-armory/releases --pubkey RWScyfG+p3nRK8aErzfiRibvvPZxxWkW694BVKpXQQJ5CelCfJKEZPXg
armory install ligolo-start --armory oscp-armory
armory install oscp-tool --armory oscp-armory
armory install oscp-upload --armory oscp-armory
armory install oscp-godpotato --armory oscp-armory
armory install oscp-snaffler --armory oscp-armory
armory install oscp-linpeas --armory oscp-armory
armory install oscp-sift --armory oscp-armory
```

## Recon and privilege checks

`oscp-tool` adds a cross-platform run list, selection by ID/name, and decoded log
output with paging/replay/head/tail options. Install it from this signed catalog,
then select a Sliver session and use `oscp-tool use <NAME|ID>`.

`oscp-upload` stages the full OS-specific target toolkit through a selected
Windows/Linux amd64 session without running tools. It prints the destination
and verifies the expected file inventory. See the toolbox repository for the
manual source-build installation workflow.

The official Sliver Armory already publishes Windows `seatbelt` and `sharpup`; install them from the Default Armory. The four `oscp-*` packages above install native extensions from the separate [toolbox repository](https://github.com/dimasma0305/oscp-toolbox-extension). They expose commands for the Windows and Linux target tools, embed the tool files, and stage them on first use. Use `oscp-winpeas` for winPEAS. Sift is separate because of its size.

## Release workflow

Pull requests and pushes to `main` validate `armory.json`. Push a semantic version tag to sign the index and publish `armory.json` and `armory.minisig` on a GitHub release. Configure the repository secret `MINISIGN_PRIVATE_KEY` with the catalog Minisign key before tagging. The private key stays outside this repository. Several entries may point to different signed packages in the same extension repository.
