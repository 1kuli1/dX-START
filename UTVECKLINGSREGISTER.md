# DX Centralen – utvecklingsregister

Inventering påbörjad 2026-12-11. Produktion: main. Utveckling: dx-centralen-utveckling. Återställningspunkt: backup-dxportalen-2026-12-11 (Git-kod, inte externa databaser).

| Prioritet | Projekt | Status |
|---|---|---|
| 1 | Separat utvecklingsgren | Skapad; separat webbpublicering återstår |
| 2 | Inventering | Pågående |
| 3 | Språköversättningar | Efterfrågat; befintlig kod ej lokaliserad |
| 4 | WSPR | Efterfrågat; befintlig kod ej lokaliserad |
| 5 | SDR-mottagarväljare | receiver-hub.html refereras; funktionstest återstår |
| 6 | Stationsdatabaser | Inventera externa beroenden |
| 7 | DX Academy | academy/index.html refereras; inventera innehåll |
| 8 | CW och digitala verktyg | Referenser i centralen.html; funktionstest återstår |
| 9 | Ubuntu-integration | Planerat |
| 10 | Drive-synkronisering | Tidigare grenar development-drive-sync och test/drive-auto-sync-20261011; granska innan återanvändning |
| 11 | Säkerhetsgranskning | Tidigare gren security-review-2026-10; granska status |

## Regler
Utveckla i utvecklingsgrenen. Ändra inte produktion förrän funktion, dataintegritet, länkar, tillgänglighet och Chrome/Firefox har testats och Tommy har godkänt publicering. Säkerhetskopiera även externa data separat. Ta inte bort befintliga funktioner förrän beroenden och återställning är verifierade.

## Bekräftade källfiler
- index.html: DXportalen – Lyssna & logga.
- centralen.html: DXportalen – Arbetsbord.
- Referenser till mottagarcentral, loggbok, karta, guider, ASTA, Academy och PWA-uppdatering. Referens är inte bevis på fungerande funktion.

Kodregistersökning efter WSPR, navigator.language, i18n och TODO gav inga träffar; detta bevisar inte att koden saknas.
