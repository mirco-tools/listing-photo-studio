# Listing Photo Studio — AI background-removal components

This repository hosts the downloadable AI background-removal components for **Listing Photo Studio**, a Windows desktop app by Uni Tools that prepares product photos for online marketplaces. It does not contain the app itself.

- Product website: https://photo.mirco-tools.com
- Support: service@mirco-tools.com

## Easiest way: download inside the app

You normally do not need this page. In Listing Photo Studio, open **Settings → AI components**, choose an effect tier, and click **Download**. The app downloads, verifies, and installs the files for you, and shows progress while it works. Components are stored on your own computer and background removal runs locally — your photos are not uploaded.

## Offline / manual download

Use this only if the in-app download cannot reach the server (for example, on a restricted network). Download the files from the [ai-components-v1 release](https://github.com/mirco-tools/listing-photo-studio/releases/tag/ai-components-v1), then in the app open **Settings → AI components → Import offline package** and select the downloaded files. The app checks each file's SHA256 before installing it; a file that does not match is rejected.

You need the runtime plus at least one effect tier:

| File | What it is | Size |
| --- | --- | --- |
| `bg-runtime-win-x64.zip` | Runtime (required, Windows x64) | 34,512,573 bytes (32.9 MB) |
| `model-standard.onnx` | Standard tier — recommended for most product photos | 98,484,532 bytes (93.9 MB) |
| `model-fine.onnx` | Fine tier — highest detail, slower | 114,538,221 bytes (109.2 MB) |
| `model-fast.onnx` | Fast tier — quickest, for simple backgrounds | 4,574,861 bytes (4.4 MB) |

SHA256 checksums:

```
443532bb2f8730d632e7cb83413d08c85a91bc99d132b52d9f68ef5543f7b2dd  bg-runtime-win-x64.zip
eff9216bb2f9d3f023d9c2b7196845a7485739ab1f231593633e4d2344ffc516  model-standard.onnx
d39b897ceb16ae654c1731f3dba0cf9b368d9cae74b5a57459b455cc8bfec402  model-fine.onnx
309c8469258dda742793dce0ebea8e6dd393174f89934733ecc8b14c76f4ddd8  model-fast.onnx
```

## Notes

- Effect quality depends on the tier and on the photo itself. If an edge does not look right, try another tier or restore the original image in the app — the original file is never changed.
- These components are provided for use with Listing Photo Studio.
- Questions or problems: service@mirco-tools.com
