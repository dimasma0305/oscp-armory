# OSCP Armory

This repository is the signed catalog for my Sliver extensions. Its `armory.json` lists packages released from separate repositories, following the layout of the official [Sliver Armory](https://github.com/sliverarmory/armory).

## Install

```text
armory add oscp-armory --url https://api.github.com/repos/dimasma0305/oscp-armory/releases --pubkey RWScyfG+p3nRK8aErzfiRibvvPZxxWkW694BVKpXQQJ5CelCfJKEZPXg
armory install ligolo-start --armory oscp-armory
armory install winpeas --armory oscp-armory
```

## Recon and privilege checks

The official Sliver Armory already publishes the Windows `seatbelt` and `sharpup` aliases, so this catalog does not duplicate them. Install them from Sliver's Default Armory with `armory install seatbelt` and `armory install sharpup`. This catalog adds the missing `winpeas` alias from a separate signed package. linPEAS is a shell script; use Sliver's `upload` and `execute` commands with the local toolkit copy.

## Release workflow

Pull requests and pushes to `main` validate `armory.json`. Push a semantic version tag, such as `v1.0.1`, to sign the index and publish `armory.json` and `armory.minisig` on a GitHub release. Configure the repository secret `MINISIGN_PRIVATE_KEY` with the catalog Minisign key before tagging. The private key stays outside this repository. Each extension entry points to its own release repository and public key.
