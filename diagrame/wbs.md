# Diagrama WBS – iOS Store Bălți

```mermaid
flowchart TD
  P[iOS Store Bălți] --> A[1. Analiză]
  P --> D[2. Design]
  P --> V[3. Dezvoltare]
  P --> T[4. Testare]
  P --> L[5. Lansare]
  P --> M[6. Mentenanță]
  A --> A1[Specificații]
  D --> D1[Wireframe pagina Acasă]
  V --> V1[Catalog și filtre]
  V --> V2[Rezervări]
  V --> V3[Comparare și favorite]
  V --> V4[Calculator trade-in]
  V --> V5[Panou de administrare]
  T --> T1[Filtre, rezervări, trade-in]
  L --> L1[Publicare pe Cloudflare Workers]
  M --> M1[CHANGELOG și Issues]
```
