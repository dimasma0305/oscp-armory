# OSCP Armory

This repository is the signed catalog for my Sliver extensions. Its `armory.json` lists packages released from separate repositories, following the layout of the official [Sliver Armory](https://github.com/sliverarmory/armory).

## Install

```text
armory add oscp-armory --url https://api.github.com/repos/dimasma0305/oscp-armory/releases --pubkey RWScyfG+p3nRK8aErzfiRibvvPZxxWkW694BVKpXQQJ5CelCfJKEZPXg
armory refresh --ignore-cache
armory install oscp-all --armory oscp-armory
```

These are standard [Armory bundles](https://github.com/sliverarmory/armory/blob/master/armory.json), supported by stock Sliver. Installation downloads packages to the client; it does not execute tools or upload them to a target.

| Bundle | Includes |
| --- | --- |
| `oscp-all` | All seven catalog packages: Windows A/B, Linux, Sift, uploader, Ligolo, tools UI |
| `oscp-windows` | Windows A/B, Sift, uploader, tools UI |
| `oscp-linux` | Linux, uploader, tools UI |

For a smaller installation, replace `oscp-all` with `oscp-windows` or `oscp-linux`.
Existing packages are skipped; add `--force` to reinstall them. Individual package
names still work. The official Default Armory's packages are not included.
If installed commands do not appear immediately in your Sliver version, reopen
the client once to use normal startup loading.

## Recon and privilege checks

`oscp-tool` adds a cross-platform run list, selection by ID/name, and decoded log
output with paging/replay/head/tail options. Install it from this signed catalog,
then select a Sliver session and use `oscp-tool use <NAME|ID>`.

`oscp-upload` stages the full OS-specific target toolkit through a selected
Windows/Linux amd64 session without running tools. It prints the destination
and verifies the expected file inventory. See the toolbox repository for the
manual source-build installation workflow.

The official Sliver Armory already publishes Windows `seatbelt` and `sharpup`; install them from the Default Armory. The four `oscp-*` packages above install native extensions from the separate [toolbox repository](https://github.com/dimasma0305/oscp-toolbox-extension). They expose commands for the Windows and Linux target tools, embed the tool files, and stage them on first use. Use `oscp-winpeas --timeout 900` to print WinPEAS output when it finishes. Sift is separate because of its size.

## Release workflow

Pull requests and pushes to `main` validate `armory.json`. Push a semantic version tag to sign the index and publish `armory.json` and `armory.minisig` on a GitHub release. Configure the repository secret `MINISIGN_PRIVATE_KEY` with the catalog Minisign key before tagging. The private key stays outside this repository. Several entries may point to different signed packages in the same extension repository.
