# Cryptoki Bridge

[![PKCS#11](https://github.com/KristianMika/cryptoki-bridge/actions/workflows/pkcs11.yaml/badge.svg)](https://github.com/KristianMika/cryptoki-bridge/actions/workflows/pkcs11.yaml) [![Docs site](https://img.shields.io/badge/docs-here-blue)](https://kristianmika.github.io/bridge-suite/components/cryptoki-bridge/)

Implementation of the Cryptoki library defined by the [PKCS#11 standard](https://docs.oasis-open.org/pkcs11/pkcs11-profiles/v3.0/os/pkcs11-profiles-v3.0-os.html) that utilizes [Meesign](https://meesign.crocs.fi.muni.cz/) for asymmetric cryptography.

For more information, navigate to the [project documentation](https://kristianmika.github.io/bridge-suite/components/cryptoki-bridge/).

## Development
Avoid using `stdout`. OpenSSH and possibly other programs which would interface with Cryptoki Bridge use `stdout` for IPC. Most notably, OpenSSH's `ssh-pkcs11-helper` uses a binary protocol over `stdout` which gets corrupted by Cryptoki Bridge prints. See [#1](https://github.com/MarekMracna/cryptoki-bridge/issues/1).
