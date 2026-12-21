# OSCP Armory

This repository is the signed catalog for my Sliver extensions. Its `armory.json` lists packages released from separate repositories, following the layout of the official [Sliver Armory](https://github.com/sliverarmory/armory).

## Install

```text
armory add oscp-armory --url https://api.github.com/repos/dimasma0305/oscp-armory/releases --pubkey RWScyfG+p3nRK8aErzfiRibvvPZxxWkW694BVKpXQQJ5CelCfJKEZPXg
armory install ligolo-start --armory oscp-armory
```

## Publish a new index

Sign `armory.json` with the catalog Minisign key. Upload `armory.json` and `armory.minisig` as assets on a new GitHub release. The private key stays outside this repository. Each extension entry points to its own release repository and public key.
