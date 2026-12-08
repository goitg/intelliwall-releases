# IntelliWall for Alta: releases

This repository only holds installers and the update feed for IntelliWall for Alta. The source code is private.

## Download

Get the latest installer from the [Releases](../../releases/latest) page: `IntelliWall-for-Alta-Setup-<version>.exe`.

## Automatic updates

Installed copies check `https://github.com/goitg/intelliwall-releases/releases/latest/download` for updates. Each release must have these four files attached:

- `IntelliWall-for-Alta-Setup-<version>.exe`
- `IntelliWall-for-Alta-Setup-<version>.exe.blockmap`
- `latest.yml`
- `latest.yml.sig` (signature of latest.yml, made with the release signing key)

The app refuses any update whose `latest.yml.sig` is missing or doesn't match, so a release without a valid signature is never installed.

Only these files belong here. Never add source code, `.pem` keys or the Code Generator.
