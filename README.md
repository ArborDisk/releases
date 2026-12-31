# ArborDisk downloads

[ArborDisk](https://arbordisk.com) shows what fills your disk, in a desktop app and in the terminal. This repository holds the downloads. The source code is not public.

Get the newest version from the [releases page](https://github.com/ArborDisk/releases/releases). The first release is coming soon.

| System | File |
| :--- | :--- |
| macOS (Apple silicon and Intel) | `ArborDisk-vX.Y.Z-macos.dmg` |
| macOS, terminal only | `arbor-vX.Y.Z-macos-universal.tar.gz` |
| Windows (x86_64) | `arbor-vX.Y.Z-windows-x86_64.zip` |
| Linux (x86_64) | `arbor-vX.Y.Z-linux-x86_64.tar.gz` |
| Linux (ARM64) | `arbor-vX.Y.Z-linux-aarch64.tar.gz` |

## Check a download

Each release has a `SHA256SUMS.txt`. Put it in the folder of your download and run:

```bash
shasum -a 256 --ignore-missing -c SHA256SUMS.txt
```

## License

ArborDisk is proprietary software of ncdents, LLC. The free features cost nothing, at home and at work. You need a license for ArborDisk Pro. App updates and security fixes are always included. See the [license agreement](LICENSE.md).

Each download has a list of the open source parts and their licenses in `THIRD-PARTY-NOTICES.txt`.

## Help

Read the [documentation](https://arbordisk.com/docs.html) or write to support@arbordisk.com.
