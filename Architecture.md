# Track 3: TPV Documentation Custom Connector ("Find My Doc" — Phase 1)

## Architecture Diagram

```mermaid
flowchart TD
    subgraph BL_Upstream["B+L Upstream (Out of Scope)"]
        A["Daily COSIMA Export (~40k Docs + Export Manifest)"]
    end

    subgraph Onix_Sync["Onix Incremental Sync Pipeline"]
        B["Cloud Scheduler (Daily Trigger)"] --> C("Connector Sync Job (Cloud Run Job)")
        S[("Secret Manager (Config / Credentials if needed)")] -.->|"Fetch Config"| C
        A -->|"1. Read Export & Manifest"| C
        C <-->|"2. Diff Against State (New / Changed / Deleted)"| L[("State Ledger (GCS / BigQuery)")]
        C -->|"3. Transform & Validate (Schema + GCS URIs)"| V{"Valid Payload and State?"}
        V -->|"Invalid"| Z["Log Errors and Alert"]
        V -->|"Valid"| IC["Verify Pre-Provisioned GCS and Data Store"]
    end

    subgraph GCP_GE["Google Cloud and Gemini Enterprise"]
        IC -->|"Verified"| D[("Cloud Storage Bucket (Docs + Metadata JSONL)")]
        C -->|"4. Stage Docs and JSONL (Remove Deleted Files)"| D
        C -->|"5. Incremental Import or Patch and Delete Removed Docs"| E[("Discovery Engine (Unstructured Data Store)")]
        D -->|"6. Index Docs via gs:// URI and Metadata"| E
        E -->|"7. Attached Data Store (No Per-Doc ACLs in Phase 1)"| F["Gemini Enterprise App (Semantic Search and Grounding)"]
    end

    subgraph BL_Enablement["B+L Enablement and Pattern Transfer"]
        F -->|"8a. Interactive Search and Chat"| G(("B+L Users (App-Level Access)"))
        F -->|"8b. Data Store Tool or Grounding"| H["Low-Code Agents"]
        T["Reusable Connector Blueprint (Config + Sync Pattern)"] -.->|"Pattern Transfer for Other Data Sources"| G
    end

    style C fill:#4285f4,stroke:#1967d2,color:#fff
    style E fill:#34a853,stroke:#188038,color:#fff
    style F fill:#fbbc04,stroke:#f29900,color:#000
    style G fill:#ea4335,stroke:#c5221f,color:#fff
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
