# Handleliste 1.1.0 – oppgradering

Appen er tilpasset det eksisterende Firebase-prosjektet `handleliste-68989` og GitHub Pages. Du skal ikke opprette et nytt prosjekt eller en ny database. Les gjennom testlisten før du inviterer flere brukere.

## 1. Oppdater sikkerhetsreglene først

1. Ta vare på en kopi av dagens `firestore.rules` (versjon 1.0), og gjerne en sikkerhetskopi av viktige data. GitHub-versjonshistorikk er ikke en sikkerhetskopi av Firestore-data.
2. Åpne https://console.firebase.google.com/project/handleliste-68989/firestore/databases/-default-/rules
3. Erstatt hele regelsettet med innholdet i den nye `firestore.rules` og trykk **Publish**. Hvis Firebase avviser reglene, ikke gjør databasen åpen; behold de gamle reglene og oppgi feilmeldingen.
4. Regler er laget for å akseptere både eksisterende dokumenter og de nye feltene. Masterdata kan bare leses og endres av brukeren selv. Listeeier kan endre navn, overføre eierskap og starte sletting. Vanlige medlemmer kan forlate listen og samarbeide om varer.

## 2. Oppdater GitHub Pages

1. Pakk ut ZIP-filen. Åpne eksisterende repository på https://github.com/lenececiliehaug/handleliste
2. Velg Code → Add file → Upload files. Erstatt disse fire filene i roten av repositoryet: `index.html`, `app.js`, `style.css`, `sw.js`. Ikonene og manifestet er uendret og trenger ikke erstattes. Du kan også laste opp `CHANGELOG.md` og `README.md` som dokumentasjon. `firestore.rules` publiseres i Firebase, ikke via GitHub Pages.
3. Commit med beskrivelsen `Release 1.1.0`. Bruk eksisterende main-branch og Pages-oppsett.
4. Åpne https://lenececiliehaug.github.io/handleliste/ og kontroller at versjonsnummeret nederst på siden er 1.1.0. Lukk appen og åpne på nytt, eventuelt last inn siden på nytt. Sørg for at alle samarbeidende brukere har ny versjon før aktiv bruk; v1.0 kan fortsatt skrive de gamle standardfeltene. Ikke slett lokal cache mens det ligger usynkroniserte endringer i appen.

## 3. Slik bruker du nye funksjoner

- **Mitt master-vareutvalg:** Velg knappen fra oversikten over handlelister. Opprett fra en eksisterende liste du allerede har tilpasset. Alternativt: velg standardutvalg eller tom master. I listeinnstillinger kan du lagre vareutvalget i master (slå sammen, med valgfri oppdatering av eksisterende varer).
- **Ny handleliste:** Velg master som utgangspunkt (forhåndsvalgt når den finnes), eksisterende liste, standardutvalg eller tomt utvalg. Ved kopiering fra eksisterende liste kan du også kopiere aktive innkjøp. Medlemmer og invitasjoner kopieres aldri.
- **Oppdater fra master:** Eieren kan velge manglende varer, vareinformasjon, kategorier, favoritter og tags. Ingen varer slettes automatisk. Aktive innkjøpsverdier beholdes.
- **Handlekurv:** Rediger antall, enhet og kommentar i Handleliste. Standardverdier redigeres i Vareutvalg. Nye valg starter med standardverdiene. Fjerning fra handlekurven nullstiller innkjøpsverdier, men beholder varen i utvalget.
- **Tags:** Legg til komma-separerte tags under redigering av en vare. Søk på en tag eller bruk tagfilteret. Velg minst én eller alle valgte tags. «Legg til alle treff» legger til bare varer som ikke allerede er valgt. Under Administrer flere varer kan du legge samme tag på flere varer. Under listeinnstillinger eller master kan du endre navn på en tag eller fjerne den fra alle varer.
- **Massesletting:** I Vareutvalg eller master velger du Administrer flere varer. Marker enkeltvarer, kategori eller alle synlige søkeresultater. Bekreft sletting; ordinær sletting påvirker den aktive listen, ikke andre lister eller master.
- **Listeinnstillinger:** Endre navn (eier), kopier liste, inviter/fjern medlemmer (eier), overfør eierskap (eier), forlat liste (medlem), slett liste (eier). Ved overføring er tidligere eier fortsatt medlem; gamle invitasjoner blir ugyldige. Ved sletting må du skrive SLETT. Listen låses først, deretter slettes varer og invitasjoner i grupper før selve listen slettes. Hvis forbindelsen brytes underveis, åpne listen og velg Innstillinger for å fullføre slettingen. Masteren påvirkes ikke.

## 4. Kontroll etter publisering – test på egne testlister

- Logg inn som eksisterende bruker; kontroller at tidligere handlelister og varer er tilgjengelige.
- Velg en eksisterende vare med standardantall 1; sett innkjøpsantall til 3. Kontroller at standardantallet fremdeles er 1. Fjern og velg varen igjen; 1 skal brukes.
- Opprett master fra en eksisterende liste; opprett deretter en ny liste fra master. Kontroller kategorier, tags, favoritter og standardverdier. Ingen varer skal være aktive ved vanlig kopiering.
- Legg til tags på flere varer; søk, filtrer og legg alle treff i handlekurven. Allerede valgte varer skal ikke få nytt antall.
- Slett flere testvarer fra master og kontroller at andre lister er uendret. Slett flere fra en testliste og kontroller at master beholdes.
- Endre master og oppdater en eksisterende testliste. Kontroller at aktive innkjøpsverdier beholdes. Test kopiering med og uten aktiv handlekurv.
- Test to bekreftede brukerkontoer. Kontroller at ikke-eier ikke kan endre navn, overføre eierskap eller slette listen, og at bare eier kan oppdatere delt liste fra master i brukergrensesnittet. Kontroller at en annen bruker ikke kan lese eller endre din master.
- Inviter en bruker. Test eierskapsoverføring, avvisning av gamle invitasjoner, åpne invitasjoner for ny eier og at tidligere eier kan forlate listen. Slett en delt testliste som eier og sjekk i Firestore at varer og invitasjoner er borte. Prøv også å slette en liste med en ubrukt invitasjon.
- Test offline ved å åpne en liste på nett, koble fra og markere varer, og deretter koble til og verifisere synkronisering. Masteradministrasjon, opprettelse/kopiering, masseendringer, sletting av lister, eierskapsoverføring og invitasjoner krever nett. Vanlige vare- og innkjøpsendringer bruker eksisterende Firestore-cache.

## 5. Datamodell og avgrensninger

- `lists/{listId}/items/{itemId}` beholdes. `qty`, `unit`, `note` er standardverdier. `cartQty`, `cartUnit`, `cartNote` er valgfrie innkjøpsfelter, og `status` er eksisterende valgt/handlet-status. `tags` er en liste med inntil 40 tags per vare. `masterId` brukes til å matche kopierte varer, med navn og kategori som reserve.
- `masters/{uid}` og `masters/{uid}/items/{itemId}` er nye, private masterdata. Kategorinavn og tags er foreløpig tekstverdier, ikke separate ID-tabeller, for å unngå en omfattende migrering. Tags oppstår når de tildeles varer. Varer sorteres alfabetisk innenfor kategorier.
- Eksisterende varer uten innkjøpsfelter bruker gamle standardverdier som utgangspunkt. Historiske standardantall som allerede ble overskrevet i v1.0 kan ikke rekonstrueres automatisk. Ingen global datamigrering kjøres.
- Kopiering, masteroppdatering og massesletting skjer i grupper på 15 dokumenter. Ved avbrudd kan en handling bli delvis utført; kontroller innholdet før du gjentar. Samtidige endringer kan gi siste-skriving-vinner på samme felt.
- Sletting av hele listen gjøres fra klienten i Spark-planen, med lås og mulighet for å fullføre. Firestore-reglene kan ikke bevise at alle underdokumenter er slettet før en eier sletter foreldredokumentet direkte via API. En strengt serverstyrt, garantert rekursiv opprydding krever en separat betrodd backend. Normal appflyt sletter varer og invitasjoner først.
- Listeeierens masterimport er begrenset i UI; generelle skriveprivilegier for medlemmer på listevarer beholdes for samarbeid. Regler håndhever eierskap på navn, medlemsstyring, overføring og listesletting. Masterdata er personlige.
- Firebase-prosjektet er ikke endret av denne leveransen. JS og service worker er syntakskontrollert. Sentrale UI-flyter er testet i Chromium ved å injisere en simulert Firebase-backend (antall, tagfilter, masterkopiering, massesletting, navneendring, eierskapsoverføring, forlate og sletting). Reelle Firestore-regler, samtidighet, nettverks- og offline-synkronisering er ikke testet mot et faktisk prosjekt eller en emulator. Test sikkerhetsregler med to kontoer og bruk testlister først.
