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
