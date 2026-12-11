# BS-RoFormer CUDA runtime (Windows x64)

Optional component for the Dublane app's BS-RoFormer separation engine. It is
never bundled with the installer (78.8 MB); the app downloads it on request and
verifies it before installing.

Release assets:

| File | What it is |
| --- | --- |
| `bsroformer-cuda-<v>.zip` | the component, 661 MiB zipped / 925 MB unpacked, flat layout |
| `bsroformer-cuda.txt` | signed index: format, kind, version, file, bytes, sha256 |
| `bsroformer-cuda.sig` | Ed25519 signature over the exact bytes of the .txt |

The app verifies the signature with its embedded public key before reading the
index, then checks the zip's sha256 and every file hash in `manifest.json`.
When the component is missing or broken, the bundled CPU build keeps working.

**Do not delete a published release.** Shipped builds resolve
`releases/latest/download/`; removing a release breaks them.

The private signing key is not in this repository and must never be committed.