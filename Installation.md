# Installation

The enablement is done using the `eopkg` toolset:

```bash
eopkg add-repo Ashtray https://solus.davidepucci.it/eopkg-index.xml.xz
```

If getting a specific repository release is desired instead:

```bash
tag="https://github.com/streambinder/ashtray/releases/download/v1"
eopkg add-repo Ashtray "${tag}/eopkg-index.xml.xz
```

## Use unstable version

```bash
eopkg add-repo Ashtray-unstable https://unstable.solus.davidepucci.it/eopkg-index.xml.xz