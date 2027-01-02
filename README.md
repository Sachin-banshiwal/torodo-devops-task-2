# kathavan-api

Catalogue API and web player shell for the Kathavan audio app.
Kathavan Audio Pvt Ltd is a fictional company created for a Torodo internship task.

Standard library only. Python 3.9 or newer.

## Run locally

```
cd src
python -m kathavan\_api
```

Then open http://127.0.0.1:8000/ and http://127.0.0.1:8000/healthz

## Run the tests

```
python -m unittest discover -s tests -v
```

## Build the release artefact

```
python build.py
```

The artefact is written to `dist/kathavan-api-<version>.tar.gz`.

## Tools

* `tools/inspect\_artifact.py` lists what is inside an artefact, compares two artefacts,
or compares an artefact with a list of file hashes from a server.
* `tools/verify\_repro.py` builds the artefact twice in two different folders and
reports every difference between the two results.
* `tools/hash\_dist.py` prints the SHA-256 of the artefact in `dist/` (used by CI).



\## Task 2: Reproducible Release Build



\### Problem

The original build was not reproducible because it contained changing timestamps, random build IDs, machine-specific paths, and inconsistent file ordering.



\### Changes Made

\- Excluded `\_\_pycache\_\_` directories from the build.

\- Sorted collected files to maintain a consistent order.

\- Removed changing metadata from BUILD-INFO.json.

\- Normalized archive timestamps, ownership, and file permissions.

\- Fixed the gzip timestamp to make compressed archives reproducible.

\- Added `.gitattributes` to maintain consistent LF line endings.



\### Verification Results

\- Command: `python tools/verify\_repro.py`

\- Result: IDENTICAL

\- Both builds generated the same SHA-256:



`73ae9d4d2e09f30391ebe65f575d7a1df4061fb6f89f4745de30a07e5ff35925`



\- Python tests: 8 passed.

\- GitHub Actions: Ubuntu build, Windows build, and comparison job passed.



\### Conclusion

The release build now produces identical artifacts across different build environments. This makes release verification more reliable using SHA-256 checksums.

