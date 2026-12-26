# Antybrowser APT repository recipe

Antybrowser is distributed as a proprietary Debian package (`antybrowser`) in
a self-hosted APT repository.

- APT repository: https://d1zi09l4abkqvm.cloudfront.net/apt/dists/stable/InRelease
- Package index: https://d1zi09l4abkqvm.cloudfront.net/apt/dists/stable/main/binary-amd64/Packages
- Direct `.deb`: https://d1zi09l4abkqvm.cloudfront.net/Antybrowser-Linux-x86_64.deb
- Upstream: https://antybrowser.com
- Download page: https://antybrowser.com/download

## Package

- Source package: `antybrowser`
- Binary package: `antybrowser`
- Architecture: amd64
- Build: electron-builder `deb` target (versioned from package.json), published by
  `script/publish-apt-repo.cjs` in the Antybrowser Electron release pipeline.
- Desktop entry: `/usr/share/applications/Antybrowser.desktop`
- Installed tree: `/opt/Antybrowser`

## APT source

```
Types: deb
URIs: https://d1zi09l4abkqvm.cloudfront.net/apt
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/antybrowser.gpg
```

Keyring: https://d1zi09l4abkqvm.cloudfront.net/apt/antybrowser-archive-keyring.gpg
