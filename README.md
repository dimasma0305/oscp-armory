# OSCP Armory

This repository is the signed catalog for my Sliver extensions. Its `armory.json` lists packages released from separate repositories, following the layout of the official [Sliver Armory](https://github.com/sliverarmory/armory).

## Install

```text
armory add oscp-armory --url https://api.github.com/repos/dimasma0305/oscp-armory/releases --pubkey RWScyfG+p3nRK8aErzfiRibvvPZxxWkW694BVKpXQQJ5CelCfJKEZPXg
armory install ligolo-start --armory oscp-armory
```

## Release workflow

Pull requests and pushes to `main` validate `armory.json`. Push a semantic version tag, such as `v1.0.1`, to sign the index and publish `armory.json` and `armory.minisig` on a GitHub release. Configure the repository secret `MINISIGN_PRIVATE_KEY` with the catalog Minisign key before tagging. The private key stays outside this repository. Each extension entry points to its own release repository and public key.
