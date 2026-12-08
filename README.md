# Handleliste – versjon 1.0

Mobiltilpasset PWA med Firebase Authentication og Cloud Firestore. Konfigurert for prosjektet `handleliste-68989`. Ingen npm, server, bygging eller Firebase Hosting er nødvendig.

## 1. Publiser sikkerhetsreglene (steg 5)

1. Gå til https://console.firebase.google.com/project/handleliste-68989/firestore/databases/-default-/rules
2. Åpne `firestore.rules` i et tekstprogram. Kopier hele innholdet.
3. Erstatt de eksisterende reglene i Firebase, og trykk **Publish**. Ikke aktiver testmodus eller åpne alle dokumenter.
4. Hvis Firebase viser en regel-/syntaksfeil, ikke løs den ved å åpne tilgangen. Be om hjelp og oppgi feilen.

Reglene krever bekreftet e-post, medlemskap i liste, og engangsinvitasjon knyttet til mottakerens e-post. Eier kan fjerne medlemmer. Alle gamle invitasjoner til listen blir ugyldige når eier fjerner et medlem; opprett nye hvis nødvendig. Listeeier kan ikke slettes eller forlate listen i versjon 1.0. Permanent sletting av en hel liste og konto er ikke implementert.

## 2. Publiser appen via GitHub Pages

1. Opprett et nytt repository, f.eks. `handleliste`, på GitHub. Bruk et separat repo fra Fortis.
2. Pakk ut ZIP-filen. Last opp innholdet (ikke selve ZIP-filen eller den ytre mappen): `index.html`, `style.css`, `app.js`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`. Du kan også legge med README og reglene som dokumentasjon, men Pages trenger dem ikke.
3. Commit filene til `main`. Velg **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**. Et offentlig repository fungerer med gratis GitHub Pages; kildekoden er da offentlig. Firebase-klientkonfigurasjonen er offentlig av design, ikke en administrativ nøkkel. Beskytt data med reglene.
4. Åpne publiseringslenken som GitHub viser, vanligvis `https://BRUKERNAVN.github.io/handleliste/`.
5. Gå til https://console.firebase.google.com/project/handleliste-68989/authentication/settings og velg **Authorized domains**. Legg til `BRUKERNAVN.github.io` (uten https:// og uten /handleliste/). Email/Password skal allerede være aktivert.
6. Bruk helst HTTPS-lenken fra GitHub ved første gangs bruk. Å åpne index.html som lokal fil er ikke en støttet måte å kjøre appen på.

## 3. Første gangs bruk

- Opprett konto og åpne bekreftelseslenken i e-posten fra Firebase. Sjekk søppelpost hvis nødvendig. Gå tilbake til appen og trykk «Jeg har bekreftet e-posten».
- Opprett en liste, f.eks. Familien. Kryss av for ferdig vareutvalg om ønskelig.
- Velg varer fra Vareutvalg, rediger antall/enhet og kommentar via mengdeknappen, marker favoritter med stjerne. I Handleliste betyr avkrysning at varen er handlet. Ferdighandlede varer kan skjules eller fjernes fra den aktive listen, men beholdes i vareutvalget.
- Åpne Innstillinger → Inviter medlem. Skriv inn personens e-postadresse, opprett invitasjon og del lenken via ønsket kanal. Invitasjonen sendes ikke automatisk fra Firebase.
- Mottakeren registrerer seg med samme e-post, bekrefter den, og åpner lenken eller limer den inn under «Bli med». Etter at den er brukt én gang, slettes invitasjonen.
- På iPhone: åpne appen i Safari → Del → Legg til på Hjem-skjerm. På Android: nettlesermeny → Installer / Legg til på startskjermen.

## 4. Testing før du deler appen

- Test med to forskjellige bekreftede kontoer og to nettlesere/enheter.
- Opprett en liste med konto A, legg til en vare. Inviter konto B. Kontroller at B kan bli med og at begge ser avkrysning, antall og kommentar endres.
- Opprett en separat liste med konto B. Kontroller at A ikke ser den. Invitasjoner skal avvises dersom feil e-post brukes, og en brukt invitasjon skal ikke kunne brukes på nytt.
- Fjern B fra listen som eier A. B skal ikke kunne hente nye data eller skrive til listen. Allerede bufrede data kan finnes lokalt; tilgangsfjerning kan ikke slette kopier som allerede er mottatt av en annen enhet.
- Test offline: Åpne en liste mens du er online, last appen på nytt online minst én gang slik at service worker kan cache app og Firebase-moduler. Slå på flymodus, kryss av en vare, og slå på nett. Kontroller synkronisering på den andre enheten. Førstegangsinnlogging, listeopprettelse og invitasjoner krever nett. Offline-støtte avhenger av nettleserens lagringsstøtte.
- Appen lagrer data i nettleserens lokale cache. Bruk personlig enhet; ved utlogging forsøker appen å tømme Firestore-cache. Hvis den ikke kan tømmes (f.eks. andre faner), slett nettstedsdata manuelt.
- Hold Spark-abonnementet hvis du vil unngå automatisk fakturering. Tjenesten kan bli begrenset hvis gratiskvotene overskrides.

## 5. Teknisk oversikt

- `lists/{listId}`: navn, eier, medlemmer, kategorier og invitasjonsversjon.
- `lists/{listId}/items/{itemId}`: varenavn, kategori, mengde, enhet, kommentar, favoritt, status (0 = ikke valgt, 1 = valgt, 2 = handlet), siste endrer og tidspunkt.
- `invites/{code}`: mottaker, liste, eier, opprettelsestid og versjon. Aksept oppdaterer medlemskap og sletter invitasjonen i én atomisk batch.
- Hver vare er et selvstendig dokument. Feltvise endringer reduserer risiko for overskriving; to samtidige endringer av samme felt følger Firestores siste-skriving-vinner-prinsipp.
- Kategorier kan legges til, fjernes når de er tomme og sorteres. Opprett en ny kategori og flytt varer individuelt hvis kategorinavn skal endres.
- Appen har ingen Analytics og sender ikke invitasjonsmail automatisk. E-postverifisering og passordreset sendes av Firebase Authentication.
- Ved oppdatering av filer: øk cacheversjonen i `sw.js` for å distribuere nye appressurser.

## Status

Førsteversjon. JavaScript er syntakskontrollert. Brukergrensesnittet er testet i Chromium med en simulert backend: varevalg, antall, kommentar, avkrysning, skjuling, fjerning, ny vare og generering av invitasjonslenke. Firebase-prosjektet ditt er ikke tilgjengelig for direkte testing fra ChatGPT. Sikkerhetsreglene må publiseres og integrasjonen testes med reelle brukere før bred deling. Se spesielt testlisten over.
