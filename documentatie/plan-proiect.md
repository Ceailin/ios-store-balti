# Planul proiectului – iOS Store Bălți

## Etape

| Nr. | Etapa | Livrabil |
|-----|-------|----------|
| 1 | Analiză | Specificații (`specificatii.md`) |
| 2 | Design | Wireframe-ul paginii Acasă și capturi ale siteului (`prototip/`) |
| 3 | Dezvoltare | Catalog, rezervări, comparare, trade-in, panou admin |
| 4 | Testare | Verificarea filtrelor, a rezervărilor și a calculatorului trade-in |
| 5 | Lansare | Publicare pe Cloudflare Workers |
| 6 | Mentenanță | Actualizări planificate în `CHANGELOG.md` |

## Riscuri

| Risc | Probabilitate | Măsură |
|------|---------------|--------|
| Stocul afișat diferă de cel din magazin | Medie | Actualizare periodică din panoul admin |
| Pierderea datelor catalogului | Scăzută | Copie de siguranță periodică |
| Rezervări neconfirmate la timp | Medie | Notificare către personal la fiecare rezervare nouă |
| Calcul greșit în trade-in | Scăzută | Teste cu valori cunoscute |

## Diagrame

Structura de lucru (WBS) este în folderul `diagrame/`.
