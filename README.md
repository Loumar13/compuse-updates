# Compuse updates

The update channel for Compuse, a voice-controlled Mac helper.

Compuse checks two small files here every 30 minutes:

- [`latest.json`](latest.json) names a finished app (`Compuse-v<N>.zip`: `Compuse.app` + `install.sh`).
- [`source.json`](source.json) names encrypted source code (`Compuse-v<N>.source`, AES-256-GCM), which the owner's Mac builds itself. The key isn't here.

If one of them is newer, Compuse downloads it, checks its SHA-256 fingerprint and bundle ID, signs it with the certificate on that Mac, swaps it in and restarts.

**Installing by hand (no download needed):** paste this into Terminal. It fetches the newest finished app from here, checks its fingerprint and installs it:

```bash
bash -c 'set -e; P=/Applications/Compuse.app/Contents/Info.plist; echo "Before: v$(/usr/libexec/PlistBuddy -c "Print :CFBundleVersion" $P 2>/dev/null || echo none)"; grep -iE "update|build" ~/Library/Logs/Compuse/activity.log 2>/dev/null | tail -5 || true; J=$(curl -fsSL https://raw.githubusercontent.com/Loumar13/compuse-updates/main/latest.json); U=$(echo "$J" | sed -n "s/.*\"url\": *\"\([^\"]*\)\".*/\1/p"); S=$(echo "$J" | sed -n "s/.*\"sha256\": *\"\([^\"]*\)\".*/\1/p"); D=$(mktemp -d); echo "Downloading $U"; curl -fsSL "$U" -o "$D/c.zip"; [ "$(shasum -a 256 "$D/c.zip" | cut -d" " -f1)" = "$S" ] || { echo "Download check failed, nothing installed"; exit 1; }; ditto -x -k "$D/c.zip" "$D"; bash "$D/install.sh"; echo "Now: v$(/usr/libexec/PlistBuddy -c "Print :CFBundleVersion" $P)"'
```
