# SECURITY POLICY - Historical Oppressor Master Repo

## Threat Model
The repository preserves public-record research about colonial conduct involving living states and
institutions. Primary risks: silent corruption of catalog entries; citation-index drift;
misrepresentation of allegation status; victim privacy; account/auth confusion.

## Integrity Controls
1. **Hash manifest:** every file is covered by `VERIFICATION_KEYS/sha256_manifest.txt`.
2. **Chain of custody:** `Master_Chain_of_Custody_Log.md` records each item's status honestly.
3. **Auth hygiene:** `GH_TOKEN`/`GITHUB_TOKEN` cleared per-command before GitHub operations; GRA-account pushes only.
4. **Provenance preservation:** no silent re-capture over a hashed artifact; new versions get new citation IDs.
5. **Victim privacy:** only publicly reported identifiers; `RESTRICTED` flag for anything else.

## Reporting
Open an issue through the GRA organization profile; do not include victim personal data.
