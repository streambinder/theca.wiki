# Installation

The enablement is done using the `eopkg` toolset:

```bash
eopkg add-repo streambinder https://solus.davidepucci.it/eopkg-index.xml.xz
```

If getting a specific repository release is desired instead:

```bash
tag="https://github.com/streambinder/ashtray/releases/download/v1"
eopkg add-repo streambinder "${tag}/eopkg-index.xml.xz
```