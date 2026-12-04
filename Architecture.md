# Track 3: TPV Documentation Custom Connector ("Find My Doc" — Phase 1)

## Architecture Diagram

```mermaid
\flowchart LR
    subgraph BL["B+L Upstream (Out of Scope)"]
        A["Daily COSIMA Export (~40k Docs)"]
    end

    subgraph Onix["Onix Incremental Sync"]
        B["Cloud Scheduler"] --> C("Cloud Run Job (Sync)")
        S[("Secret Manager")] -.->|"Config"| C
        A -->|"1. Read Export"| C
        C <-->|"2. Diff State"| L[("State Ledger (GCS / BQ)")]
        C -->|"3. Validate"| V{"Valid?"}
        V -->|"No"| Z["Log & Alert"]
        V -->|"Yes"| IC["Verify GCS & Store"]
    end

    subgraph GCP["Cloud & Gemini Enterprise"]
        IC --> D[("GCS Bucket (Docs + JSONL)")]
        C -->|"4. Stage & Delete"| D
        C -->|"5. Import / Patch / Delete"| E[("Discovery Engine Store")]
        D -->|"6. Index gs:// Docs"| E
        E -->|"7. Attach (No Per-Doc ACLs)"| F["Gemini Enterprise App"]
    end

    subgraph Enablement["B+L Enablement & Reuse"]
        F -->|"8a. Search & Chat"| G(("B+L Users"))
        F -->|"8b. Grounding"| H["Low-Code Agents"]
        T["Reusable Blueprint"] -.->|"Pattern Transfer"| G
    end

    style C fill:#4285f4,stroke:#1967d2,color:#fff
    style E fill:#34a853,stroke:#188038,color:#fff
    style F fill:#fbbc04,stroke:#f29900,color:#000
    style G fill:#ea4335,stroke:#c5221f,color:#fff```
```

## What This Connector Does

This connector incrementally syncs exported COSIMA documents (~40,000 docs) to Cloud Storage and Google Discovery Engine following a repeatable **Fetch/Diff → Transform → Sync** pattern (with no per-document ACLs in Phase 1 and the upstream COSIMA export job owned by B+L):

1. **FETCH & DIFF** — Reads B+L's daily COSIMA export and compares document IDs, versions/hashes, or timestamps against a state ledger to identify new, modified, and deleted documents
2. **STAGE & EXTRACT** — Stages new/modified files and metadata in Cloud Storage while marking removed files/IDs for cleanup
3. **TRANSFORM** — Converts added/changed COSIMA records and metadata into Discovery Engine Document JSONL entries referencing `gs://` file URIs
4. **VALIDATE** — Checks required fields, schema, and state consistency before syncing (logging errors and alerting on invalid batches)
5. **INFRASTRUCTURE CHECK** — Verifies that the target Cloud Storage bucket and Discovery Engine unstructured data store are provisioned and accessible
6. **UPLOAD** — Writes staged documents and JSONL manifests to the Cloud Storage bucket (and removes deleted staged items)
7. **SYNC (IMPORT & DELETE)** — Runs incremental Discovery Engine document imports/upserts for new/changed docs and deletes removed document IDs
8. **SEARCH & ENABLE** — Makes indexed documents searchable in the Gemini Enterprise app for B+L interactive search, low-code agents, and reusable pattern transfer to other data sources

## Data Flow

```text
B+L Daily COSIMA Export (~40k docs + export manifest)
        ↓
    Cloud Run Job Reads & Diffs Against State Ledger:
    ├─ New / Modified → stage doc in GCS + mark for upsert
    ├─ Unchanged      → skip re-upload / re-index
    └─ Deleted        → remove staged doc + mark ID for deletion
        ↓
    Transforms Added/Changed to Documents:
    ├─ jsonData: {"title": "...", "doc_type": "...", "source_uri": "..."}
    └─ content: {"mimeType": "application/pdf", "uri": "gs://<bucket>/cosima/docs/<id>.pdf"}
        ↓
    Uploads Manifest to GCS as JSONL:
    {"id":"cosima-123","jsonData":"...","content":{"mimeType":"application/pdf","uri":"gs://..."}}
        ↓
    Discovery Engine Imports/Patches & Deletes Removed IDs → Indexes → Searchable in GE!
```
