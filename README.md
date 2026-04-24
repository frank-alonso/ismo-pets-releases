# ISMO Pets Releases

Firmware binaries and signed manifests for the ISMO Pets device.

**This repository is a machine-readable release channel.** Binaries here are
Ed25519-signed and intended for consumption by authorized ISMO Pets devices
only.

## Release artifacts

Each tagged release contains:
- `firmware.bin` — ESP32 firmware binary
- `manifest.json` — fixed 5-field release metadata (version, min_supported_version, binary_url, binary_sha256, binary_size)
- `manifest.json.sig` — raw 64-byte Ed25519 detached signature over manifest.json

Signatures are verified device-side using Ed25519 public keys baked into
firmware. See [LICENSE](LICENSE) for terms.

## For humans

If you are an ISMO Pets owner, your device handles updates automatically.
You do not need to download anything here.

If you are a security researcher or journalist interested in the design of
this update mechanism, the signing architecture is described in the
[ismo-handheld-prototype](https://github.com/frank-alonso/ismo-handheld-prototype)
source repository.
