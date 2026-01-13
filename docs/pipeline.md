## 🏎️ Driver Performance Index – Metric Flow

```mermaid
flowchart LR
    A[Pressure Exposure<br/>• Traffic<br/>• Grid Position<br/>• Stint Length] --> B[PES<br/>Pressure Exposure Score]

    C[Performance Response<br/>• Overtakes<br/>• Defense<br/>• Consistency] --> D[PRS<br/>Performance Response Score]

    E[Race Results<br/>• Finish Position<br/>• Points<br/>• DNFs] --> F[Race Impact Score]

    B --> G[DPI Engine]
    D --> G
    F --> G

    G --> H[DPI<br/>Driver Performance Index]

    H --> I[Visuals<br/>• Radar Charts<br/>• Team Comparisons<br/>• Driver Rankings]
