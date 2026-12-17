# Optical Disc Manifest

A tool-neutral JSON format that records what was **observed** on a DVD,
Blu-ray, or UHD Blu-ray disc: its identifiers, complete file inventory, titles,
chapters, segments, and declared streams. It does not record editorial
classification such as "main feature" or "episode".

> **Status: draft.** v1 may change incompatibly until `v1.0.0` is tagged.

| | |
|---|---|
| Specification | [`specification/v1`](specification/v1/README.md) |
| JSON Schema | [`schemas/v1/optical-disc-manifest.schema.json`](schemas/v1/optical-disc-manifest.schema.json) |
| Examples | [`examples/v1`](examples/v1) |
| Tests | [`tests`](tests) |
| Filename suffix | `.odm.json` |
| Media type (draft) | `application/vnd.thediscdb.optical-disc-manifest+json` |

## Minimal manifest

```json
{
  "schemaVersion": 1,
  "producer": { "name": "my-scanner", "version": "1.0.0" },
  "disc": {
    "format": "blu-ray",
    "identifiers": [
      { "kind": "thediscdb-content-hash", "value": "D86ABC728DF7FB7A74E6FABFFC1BD47C" }
    ],
    "files": [
      { "path": "BDMV/STREAM/00001.m2ts", "sizeBytes": 1024 }
    ]
  }
}
```

## Running the tests

The test suite checks every file in `tests/valid` and `examples` (each must
pass) and every file in `tests/invalid` (each must fail; the filename gives
the reason). It requires [PowerShell 7.4+](https://aka.ms/powershell):

```powershell
pwsh ./tests/Run-Tests.ps1
```

`tests/Get-ContentHash.ps1` and `tests/Get-Matrix256.ps1` are reference
implementations of the two derived identifiers.

## License

[Apache 2.0](LICENSE)

## OdmScanner release preparation

The public scanner is **OdmScanner**, maintained in
[TheDiscDb/tools](https://github.com/TheDiscDb/tools/tree/main/tools/OdmScanner)
using shared libraries in [TheDiscDb/web](https://github.com/TheDiscDb/web).
This repository is the release destination, not the scanner source tree.
The first stable scanner release and specification `v1.0.0` are being prepared;
no stable availability is implied by these instructions.

The public tool provides mounted-disc/folder discovery and scanning, ODM output
and concise stderr diagnostics. The separate `OdmScanner.Dev` harness retains
capture/replay, MakeMKV comparisons, corpora and TheDiscDb-specific parity tools.
Captures and logs are not manifests and must not be published without review.

### Stable-release gate

Before tagging spec `v1.0.0` and publishing `odm-scanner-v1.0.0`:

- Land the reconciled specification, schema, examples and reference tests.
- Land matching web/tools changes and record their exact commits in release
  provenance; verify the bundled schema/fixtures match their canonical pin.
- Verify new uploads accept only the final contract and preserve necessary
  internal legacy reads. Existing data migration is a separate task.
- Build all six self-contained packages: Windows, Linux and macOS, each x64/ARM64.
- Test extracted packages on every advertised target, including fixture scans,
  conformance, runtime inclusion, permissions, errors and overwrite protection.
  Cross-publishing is not execution evidence. Record physical-disc checks
  separately from copied navigation-fixture checks.
- Review licensing/notices and unsigned/not-notarized macOS limitations.
- Include all six archives, SHA-256 checksums, release manifest, exact source
  links, usage and the old-draft compatibility notice in the draft release.
- Obtain explicit authorization before creating tags or making releases public.

Build/test/publish scripts live in `tools/scripts` in the tools repository.
Publication defaults to a draft; existing assets must never be overwritten.
After an uncertain upload, inspect the existing release rather than retrying.
Published schemas are immutable. Until these gates are satisfied, v1 remains draft.