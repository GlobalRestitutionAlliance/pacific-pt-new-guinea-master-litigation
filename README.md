# Portugal / Spain - Colonial Claims and Trade in New Guinea (Master Litigation Framework)

**Theater:** Pacific / New Guinea - **Offending nation:** `PT` (Portugal; Spain co-recorded 1545) - **Track:** Historical
**Status:** Framework/Scaffold - for counsel/organization tailoring - **Generated:** 2026-12-21

## Scope
This repository documents Portuguese and Spanish claims, exploration and trade conduct touching
New Guinea from 1526, including the 1545 Spanish claim. It is one node of the per-oppressor family.

- Primary subject: the Papuan peoples of the island and island chains.
- Iberian claims were asserted on paper without effective occupation; the catalog records what is documented.
- Items are **research targets**: `RESEARCH_QUEUE` / `PENDING_PRIMARY_SOURCE` until a primary
  source is captured, hashed and reviewed. Nothing here is verified.

## Guardrails
- No fabricated citations, docket numbers, archival IDs, amounts or authenticated-evidence claims.
- No citation marked `VERIFIED` without a local hashed source artifact + human sign-off.
- Papuans are the self-determination claimants (see `00_Master_Knowledge_Base/self_determination_requests.md`).

## Key paths
- `00_Master_Knowledge_Base/` - catalog, claim register, actors, self-determination file
- `pipeline/generate_vectors.py` - generates `.antigravity/knowledge/vector-index/` from the catalog
- `03_Evidentiary_Exhibits/` - citation index, intake log, immutable ledger
- `VERIFICATION_KEYS/sha256_manifest.txt` - integrity manifest
