# Hammer Phoenix releases

Binary releases and signed update manifests of Hammer Phoenix (closed alpha).

- `hammer_phoenix.exe` is a single encrypted file. It does nothing without a key that the access server
  releases only to allowlisted Steam accounts.
- `manifest.json` is the update manifest of the channel `alpha-closed`, signed with Ed25519. The editor checks the
  signature, the channel, the expiry, the version and the file hash before it installs anything.

Source code and issues are in a private repository. There is nothing to build here.
