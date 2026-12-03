# Klevix releases

Downloads for [Klevix](https://klevix.klembyte.com), the Linux distribution by
Klembyte. The source code lives in
[klembyte-official/klevix-os](https://github.com/klembyte-official/klevix-os).

## ISO images

Every release is a [GitHub Release](https://github.com/klembyte-official/klevix-releases/releases)
with the ISO, its SHA256 checksum and a detached GPG signature. The download
page is https://klevix.klembyte.com/download.

Verify a download:

```sh
sha256sum -c klevix-<version>-<build>-amd64.iso.sha256
curl -fsSLO https://klembyte-official.github.io/klevix-releases/apt/klevix-archive.asc
gpg --import klevix-archive.asc
gpg --verify klevix-<version>-<build>-amd64.iso.sig klevix-<version>-<build>-amd64.iso
```

## apt repository

Klevix systems receive Klevix's own packages from the signed apt repository at
`https://klembyte-official.github.io/klevix-releases/apt`, served from the
`gh-pages` branch. Installed systems are already set up for it.

Releases and the repository are published by the release pipeline of
klevix-os. Do not commit to this repository by hand.

Copyright (C) 2026 Klembyte. Klevix is free software under GPL-3.0-or-later.
