# Real Blind World audio packs

Audio packs for the game Real Blind World, served as plain static files so the app can download them in the background.

## Encryption

Every file in `packs/` is encrypted with AES-256-CTR. Each file begins with 16 random nonce bytes, followed by the ciphertext. One 256-bit key covers all the packs, and that key is built into the app. It is not in this repository and not in `index.json`.

The app downloads a chunk whole, checks the ciphertext sha256, decrypts it, checks the pack sha256, then stitches the pack together. Both hashes are built into the app.

## Files

| File | Ciphertext bytes | Ciphertext sha256 |
| --- | --- | --- |
| `packs/en-voices-part01` | 10413243 | `635a55d936047dce502d8b8862bc754a11fc74da267fd85e8431548036a25177` |
| `packs/hi-voices-part01` | 11594721 | `f26245cdd589a40b17276561b6d4ae3ab5b7e3644594ff34e44cf6f625f2d00f` |
| `packs/effects-part01` | 20971536 | `cbcddfaf7bd8688fad4dc65d94fc8544bf35e93037712854feee596e1e4aad61` |
| `packs/effects-part02` | 20741060 | `ae5e4924b42077da34d4ae0b9182c5eb21a46c459bad8f20d8ece2dbcfc51173` |
| `packs/music-part01` | 12192733 | `5227d6808db84d0f6fa6a44d056375018ce50f7d8da3ec9b8d7d7aa42893de1d` |
| `packs/effects-part01a` | 10428157 | `4bc4e2a925e46da773e46944b9e4713733ae5f7338fbcbc8d6b994ccabae0485` |
| `packs/effects-part01b` | 10428157 | `a6de1de4e63cab8b24c051e938bba4be0402a69257f23b11f4455ea5c01398d5` |
| `packs/effects-part02a` | 10428157 | `4a542038d96c48185015975c32d23755d273e9b85e240dce96caf8404121642e` |
| `packs/effects-part02b` | 10428157 | `21ce5fcb93c0c0509aa93047429983346226d7a688f75e105bacea0f1695c6d7` |

`index.json` describes the packs and chunks for reference. The app does not read it.

The `content/` folder holds the game data files, encrypted the same way as the packs, with the same key held in the app.
