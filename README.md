# FunBot Studio updates

This is where FunBot Studio gets its updates. FunBot's own release job puts each new version here. Nobody edits it by hand.

- **Releases** (`studio-v<version>`) hold the Windows installer, its SHA-256 and its signature.
- **`studio/`** holds the small record that funbot.app reads to tell Studio a new version is out.

Every installer is signed with FunBot's own key. Studio checks the signature and the SHA-256 before it installs anything, and it only takes updates through funbot.app.

To get FunBot Studio, go to [funbot.app](https://funbot.app). For help, use FunBot Studio's "Send a bug report" button or contact us through funbot.app. This repository doesn't take issues or pull requests.
