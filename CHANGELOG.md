# Endringslogg – Handleliste

## 1.1.0 – 9. desember 2026

- Personlig master-vareutvalg i Firestore, med privat tilgang, kategorier, standardverdier, favoritter og tags.
- Opprett master fra en tilpasset liste, appens standardutvalg eller et tomt utvalg. Lagre enkeltvarer eller slå sammen et listeutvalg med master. Nye lister kan kopieres fra master, eksisterende liste, standardutvalg eller tomt utvalg.
- Oppdater eksisterende liste fra master med valg for manglende varer, standardinformasjon, kategorier, favoritter og tags. Ingen automatisk sletting fra andre lister.
- Separate innkjøpsverdier for antall, enhet og kommentar; tidligere data leses med tilbakefall til de eksisterende feltene. Standardverdier endres ikke fra handlekurven.
- Tags: søk, filtrer (minst én/alle), legg alle treff i handlekurven uten duplikater, tildel tags til flere varer og gi tags nytt navn eller fjern dem.
- Massemarkering og sletting av varer i master og ordinært vareutvalg, inkludert kategori og søkeresultat.
- Kopiering av handlelister med valgfri aktiv handlekurv, uten kopiering av medlemmer.
- Eierstyrt navneendring (beholdt), eierskapsoverføring og sletting av hele handlelisten. Medlem kan forlate listen (beholdt). Gamle invitasjoner ugyldiggjøres ved overføring.
- Versjonsnummer i appen og oppdatert service-worker-cache. Utvidede sikkerhetsregler.

## 1.0.0

- Første versjon med felles handlelister, e-postinnlogging, vareutvalg, favoritter, kategorier, invitasjoner og offline-cache.
