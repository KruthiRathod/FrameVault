# FrameVault v0.1.0

**Versioned backups and verified recovery** for a camera card, media folder, or any local folder. A standalone Python command-line tool, not the full PreserveFrame suite.

FrameVault is separate from FrameSafe (transfer verification) and FrameProof (media stream integrity). It keeps named, immutable snapshots, with a SHA-256 manifest and verified restoration. It does not change, re-encode, rename, or erase the source media.

## Run

Python 3.10+ on Windows, macOS or Linux. No third-party runtime packages. From the extracted source directory:

```sh
python -m framevault --version
python -m framevault --help
python -m framevault backup "/camera/card" "/media/vault" shoot001
python -m framevault verify "/media/vault" shoot001
python -m framevault restore "/media/vault" shoot001 "/media/recovered-shoot001"
python -m framevault list "/media/vault"
```

Windows example:

```powershell
py -m framevault backup "E:\DCIM" "D:\FilmVault" Day01-v001
py -m framevault verify "D:\FilmVault" Day01-v001
py -m framevault restore "D:\FilmVault" Day01-v001 "D:\Recovered-Day01"
```

The restore directory **must not exist**, and its parent directory must already exist. A new snapshot requires a different name; a committed snapshot is never overwritten. Successful commands return JSON, checks report nonzero exit codes on errors, and interruption returns 130. The package can also be installed locally with `python -m pip install .` if setuptools is available.

## How it works

- Scan the user-selected source, reject special files/symlinks/reparse points and unsafe, duplicate or case-colliding paths. Preserve empty directories.
- Copy each regular file exclusively to a private scratch payload, flush, re-read and compare SHA-256 and byte count with source.
- Freeze the source inventory and verify each source and destination payload again; publish the final manifest atomically under an exclusive snapshot lock.
- Resume an incomplete backup using exactly the same source/vault/name. Existing matching payloads are reused only after full verification. A changed inventory or corrupted previously written payload is refused rather than silently overwritten.
- Verify every payload against the manifest before restoration. Restore to a new directory; verify each newly copied file and then all files again.
- Store each snapshot under `VAULT/NAME`: `plan.json`, `files/00000000.bin`, etc., and `manifest.json`. The manifest is the authoritative completion marker. The plan also records the local source pathname.

An interrupted backup retains completed verified payloads, which can be reused. If abruptly killed (rather than interrupted normally), a stale `.lock` can remain: **first confirm the prior process is not running** and no other writer exists, then remove only that stale lock file and repeat the same command. Or choose a new snapshot. Interrupted restores retain partial output; retry to another new destination after reviewing it. No automatic deletion of source or restored data.

## Limits and safety

- Trusted local filesystem only. Do not run multiple writers against a snapshot, modify a vault manually during an operation, or back up source files actively changing. No atomic filesystem-wide snapshot guarantee. SHA-256 provides very strong detection of accidental byte changes; no digital signature or protection from an attacker who rewrites both files and manifest.
- Full snapshots, file-level resume, no deduplication between snapshots, no byte-range resume, encryption, compression, cloud synchronization or network transfer. Backup and verification require multiple full reads; enough disk space is required for the complete snapshot. File modification times are restored where supported; ownership, ACLs, creation dates, xattrs, special files and alternate data streams are not preserved.
- Requires portable filenames. Directory links and junctions are refused. Windows/macOS and physical memory-card tests are not certified by a local Linux test; hosted CI is configured but must run on release.
- Release candidate-level initial version. Use independent backups before relying on any new transfer or backup tool. Never erase camera media based on a single copy.

## Testing

```sh
python -m unittest discover -s tests -v
```

Tests cover exact copy/restore, multiple versions, immutability, corruption, collisions, path traversal, symlinks, interruption/resume and the actual CLI. Tests use temporary synthetic media only.

Copyright retained by the project owner. No redistribution license is granted by this repository's visibility.
