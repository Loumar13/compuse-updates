# Compuse updates

The update channel for Compuse (Rocky, the voice-controlled Mac helper).

Rocky reads [`latest.json`](latest.json) every few hours. When it names a newer build, Rocky downloads the zip next to it,
checks its SHA-256 fingerprint and bundle ID, signs it with the certificate on your own Mac, swaps it in and restarts.

This repository holds only the finished app (`Compuse-<build>.zip`: `Compuse.app` + `install.sh`). No source code, no keys.

**Installing by hand:** download the newest `Compuse-<build>.zip`, then in Terminal:

```bash
bash -c 'set -e; Z=$(ls -t ~/Downloads/Compuse*.zip | head -1); echo "Using $Z"; rm -rf /tmp/compuse-install; mkdir /tmp/compuse-install; ditto -x -k "$Z" /tmp/compuse-install; bash /tmp/compuse-install/install.sh'
```
