# AIRE OTA -- dev channel

Firmware images and `manifest.json` for the **dev** update channel.

Hubs fetch `manifest.json` over HTTPS from raw.githubusercontent.com and
verify every image against an RSA-2048 signature compiled into the
firmware. The transport is not the protection -- the signature is -- so
this repository is public by design.

**Do not commit signing keys here.** Images only.

Manifest URL:

    https://raw.githubusercontent.com/<USER>/aire-ota-dev/main/manifest.json
