# Specificații – iOS Store Bălți

Site: https://ios-store.calinfintina.workers.dev

## 1. Descriere

iOS Store Bălți este vitrina online a unui magazin fizic de produse Apple (Str. Ștefan cel Mare 57, Bălți). Site-ul nu primește plăți online: clientul rezervă un produs, magazinul îl sună pentru confirmare, iar plata se face în magazin. Programul este luni–sâmbătă, 09:00–18:00.

## 2. Utilizatori

- **Clientul** – vizitatorul care caută un produs, îl compară și îl rezervă.
- **Personalul magazinului** – gestionează produsele, stocul și rezervările din panoul de administrare.

## 3. Cerințe funcționale

| Cod | Cerință |
|-----|---------|
| CF1 | Pagina Acasă cu ofertă principală și acces rapid la categorii (iPhone, iPad, MacBook, AirPods, Folosite). |
| CF2 | Catalog cu filtre după preț, tip produs, stare, model, memorie, culoare și sortare. |
| CF3 | Carduri de produs cu model, memorie, culoare, starea bateriei, stare, preț în MDL și buton „Rezervă”. |
| CF4 | Rezervare online fără plată; lista rezervărilor clientului. |
| CF5 | Comparare de până la 3 modele de același tip. |
| CF6 | Listă de favorite. |
| CF7 | Calculator trade-in: memorie, starea telefonului, starea bateriei → valoare estimată și diferența lunară pe 24 de luni. |
| CF8 | Pagina Servicii: reparații și diagnoză. |
| CF9 | Comutare limbă RO / RU și temă întunecată. |
| CF10 | Secțiuni FAQ și „De ce noi” (garanție, rate, service). |
| CF11 | Locație cu hartă încărcată doar cu acordul utilizatorului, buton de apel și link Instagram. |
| CF12 | Pagini legale: Termeni și condiții, Politica de confidențialitate. |
| CF13 | Panou de administrare: creare/editare produse, stoc, cereri de rezervare, statistici locale. |

## 4. Cerințe nefuncționale

- Găzduire pe Cloudflare Workers.
- Site-ul nu setează cookie-uri proprii, doar păstrează preferințele utilizatorului.
- Imagini în format WebP, pentru încărcare rapidă.
- Interfață în limba română, cu variantă în rusă.

## 5. Restricții

- Fără plată online.
- Rezervările se confirmă telefonic de către personal.
