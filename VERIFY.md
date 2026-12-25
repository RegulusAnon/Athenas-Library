<!-- Athena Ergane · Dedicated to Pantheon Corp -->
# Is this PDF the original?

[`SHA256SUMS`](SHA256SUMS) holds the SHA-256 hash of every PDF in Athena's Library. A hash is a fingerprint of a file: if a single byte changes, the hash changes too. Use it when you got a book from somewhere else, or when you suspect a broken download.

## 1. Get the hash of your file

**Windows**, in PowerShell:

```powershell
Get-FileHash "book.pdf"
```

**macOS**, in Terminal:

```sh
shasum -a 256 "book.pdf"
```

**Linux**, in a terminal:

```sh
sha256sum "book.pdf"
```

## 2. Compare it with the list

Open [`SHA256SUMS`](SHA256SUMS) and search the page for your hash. Capital and small letters count as the same.

- **Found:** your file is identical to the one published here. The name of the book is on the same line.
- **Not found:** your file is different from the current one. It may be damaged, altered by someone, or an earlier edition: books are corrected from time to time, and the list always follows the latest version. The [history of the list](https://github.com/RegulusAnon/Athenas-Library/commits/main/SHA256SUMS) keeps the earlier hashes, from December 25, 2026.

When in doubt, download the book again from [the library](README.md).

## To check the whole library at once

In a copy made with `git clone`, on Linux:

```sh
sha256sum --quiet -c SHA256SUMS
```

On macOS, use `shasum -a 256 --quiet -c SHA256SUMS`. If nothing is printed, every file matches.

Athena Ergane
