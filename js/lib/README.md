# Bundled runtime libraries

These files load locally with the xite. Keep the matching MIT license files when updating them.

| File | Source | SHA-256 |
| --- | --- | --- |
| `epixframe.min.js` | [EpixFrame at `0f168e20`](https://github.com/EpixZone/epixframe/blob/0f168e201b9d46525aa7f4aa47e9a15e69cb0ad8/dist/epixframe.min.js) | `2a18e077222ea99523affdb101461692263b4e55451d85898b4765ccedaec543` |
| `ethers.umd.min.js` | [https://cdnjs.cloudflare.com/ajax/libs/ethers/6.13.4/ethers.umd.min.js](https://cdnjs.cloudflare.com/ajax/libs/ethers/6.13.4/ethers.umd.min.js) | `fd66c04651929c6a37806a37e8217e6b6aac07c7e816ad478f52690b7429bc61` |
| `epixkit.js` | [EpixKit at `dbba4072`](https://github.com/EpixZone/epixkit/blob/dbba4072f0182c0636b493d232f53d40c73794e3/epixkit.js) | `78cb9e941eb6d6dccf086d535ece969fb99fd8a1a3537ee6ed8f34ecb0434b5c` |

EpixFrame and EpixKit are copied unchanged from the commits above. ethers preserves the bytes served by its pinned CDN URL on 2026-11-05.

After updating source files, use the normal authorized xite signing and publishing process so the signed file manifest includes these assets. Do not edit the existing signature by hand.
