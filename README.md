# Node.js 24.24.0 ARMv7 builder

Minimal public GitHub Actions repository for cross-compiling the official
Node.js v24.24.0 source for ARMv7 hard-float Linux.

- Source: official `https://nodejs.org/dist/v24.24.0/node-v24.24.0.tar.xz`
- Integrity: verified against official `SHASUMS256.txt`
- Target: `linux-armv7l` / hard-float, `--partly-static`
- Output: `node-v24.24.0-linux-armv7l.tar.xz`
- Release tag: `v24.24.0-armv7l`

Run the `Build Node.js 24.24.0 for ARMv7` workflow manually from the Actions tab.
The finished archive is published as a public GitHub Release asset and as a
workflow artifact.
