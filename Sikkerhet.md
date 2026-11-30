# Sikkerhetstiltak

## Autentisering
- **ASP.NET Core Identity** håndterer brukere og passord. Passordene lagres som hash, aldri i klartekst.
- **Passordkrav:** minst 6 tegn, med stor og liten bokstav, tall og spesialtegn (standardkravene i Identity).
- **Lockout:** kontoen låses etter 10 feil passordforsøk.
- **Samme feilmelding** ved ukjent e-post og feil passord, så det ikke går an å finne ut hvilke e-poster som finnes.
- **Glemt passord** gir samme svar uansett om e-posten finnes eller ikke.
- **Utlogging** krever et POST-skjema med antiforgery-token.

## Autorisasjon
- Tilgang styres med `[Authorize]` og `[Authorize(Roles = …)]` på kontrollere og actions.
- Behov, logg og eksport er bare for administrator og koordinator. Bare administratoren kan opprette brukere.
- Ressursleverandører ser og endrer bare sine egne ressurser. Dette sjekkes på serveren, ikke bare i visningen.
- Telefonnummer på behov sendes bare til administrator og koordinator.
- Etter innlogging sendes brukeren bare videre til adresser på samme nettsted (beskyttelse mot open redirect).

## Beskyttelse mot vanlige angrep

| Angrep | Tiltak |
|---|---|
| SQL-injeksjon | All databasetilgang går gjennom Entity Framework Core, som bruker parametriserte spørringer. Appen kobler til som `appbruker`, som bare kan lese og endre rader, ikke lage, slette eller endre tabeller |
| CSRF | Antiforgery-token valideres automatisk på alle POST-forespørsler (`AutoValidateAntiforgeryTokenAttribute`) |
| XSS | Razor HTML-koder all output. Content-Security-Policy med nonce stopper inline-skript som ikke er våre |
| Clickjacking | `X-Frame-Options: DENY` og `frame-ancestors 'none'` |
| Store forespørsler | Kestrel begrenser forespørsler til 30 MB |

## Sikkerhetsheadere

`SecurityHeaders` setter disse på alle svar:

| Header | Verdi |
|---|---|
| `Content-Security-Policy` | Bare egne skript og skript med riktig nonce, og bare godkjente kart- og CDN-adresser |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

`Server`-headeren er skjult, så det ikke vises hvilken webserver som brukes.

## HTTPS
- HTTPS-endepunkt med eget utviklersertifikat når sertifikatet finnes.
- Utenfor Development brukes HSTS og omdirigering til HTTPS.

## Database og hemmeligheter
- Appen bruker `appbruker` med bare `SELECT, INSERT, UPDATE, DELETE` på `Mapdb`. `root` brukes bare til migreringer ved oppstart.
- Passord og tilkoblingsstrenger kommer fra Aspire og user-secrets. Ingen hemmeligheter ligger i repoet.

## Docker
- Webappen kjører som en vanlig bruker uten root-tilgang i containeren.

## Feilhåndtering
- Utenfor Development vises en generell feilside uten tekniske detaljer.
- Ukjente adresser gir en egen 404-side.

## Personvern
- Siden **Personvern** forklarer hvilke data som lagres, og hvilke eksterne tjenester som får koordinater.
- Endringer på behov loggføres med bruker og tidspunkt.
