# Update format 1

The stable channel uses updates/engine.json and updates/catalog.json on the main branch. Each has a detached .sig file. The engine record uses the same format and a single current engine target. Check this before reading the full catalog. Keep the format 1 bootstrap record readable by older clients.

Read the signed bytes as UTF-8 with LF line endings. Each release is a single compact JSON object. Catalog rows use descending build order. Public versions are three decimal numbers. The order is independent of the public version. Schema 1 supports per-user and machine installations on Windows x64. An unavailable or withdrawn release cannot be selected.

Version V resolves to https://github.com/Synaph-Software/apollo/releases/download/vV/ with ApolloSetup.exe, Apollo-V-win-x64.zip, release.json, release.json.sig and SHA256SUMS.txt. Size and sha256 cover Setup. archiveSize and archiveSha256 cover the ZIP. Verify the immutable release record and compare the expected file size and SHA-256 before using the download.

The detached signature uses RSA-3072 with PKCS#1 v1.5 and SHA-256. Fields are separated by a single ASCII space. The first four are apollo-v1, key epoch, Unix expiration and a lowercase hexadecimal public modulus with exponent 65537. The fifth is a root signature on the first four fields. The sixth signs those same four fields followed by the role and lowercase SHA-256 of the exact document. Roles are engine, catalog, release and payload. Only immutable release and payload records use expiration 0. Reject a lower epoch or sequence and retry temporary signature mismatches. Trust starts with the verification root in the client. An independent copy of that root is necessary when checking a first download.
