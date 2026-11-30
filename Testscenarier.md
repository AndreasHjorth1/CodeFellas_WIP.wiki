# Testscenarier

## Enhetstesting

Testene ligger i `Prosjekt.Xunit.Test` og bruker xUnit v3. De kjøres fra mappen `Prosjekt` med:
```
dotnet test
```
De kjøres også automatisk i GitHub Actions på hver pull request og push mot `main`.

- **Kontrollertestene** bruker falske repositories (`Fakes/`), så de tester logikken uten database.
- **Repositorytestene** bruker ekte EF Core mot SQLite i minnet, så spørringer og lagring testes ende til ende.

| Testklasse | Hva testes | Antall |
|---|---|---|
| `AccountControllerTest` | Innlogging, lockout, samme feilmelding ved ukjent e-post og feil passord, open redirect, registrering, opprette bruker (bare admin), glemt og tilbakestilling av passord | 35 |
| `NeedControllerTest` | Opprette, redigere og slette behov, validering, statusflyt, matching, tildeling, løst/uløst, telefonnummer per rolle | 56 |
| `ResourceControllerTest` | Opprette, redigere og slette ressurser, validering, at brukere bare ser og endrer egne ressurser | 37 |
| `ExportControllerTest` | CSV og GeoJSON: filtrering, sortering, norske kategorinavn, semikolon i tekst, UTC-tid | 9 |
| `ProfileControllerTest` | Vise profil og endre telefonnummer | 4 |
| `NotificationControllerTest` | Vise varsler | 3 |
| `HomeControllerTest` | Visninger og feilside | 3 |
| `NeedRepositoryTest`, `ResourceRepositoryTest`, `NotificationRepositoryTest` | Lagring og spørringer mot SQLite | 20 |
| `EntryStatusFlowTest` | Regler for statusflyt | 4 |
| `DataSeederTest` | Eksempeldata: ingen duplikater, riktige eiere, fornuftige datoer | 10 |
| `SecurityHeadersTest` | Sikkerhetsheadere og CSP-nonce | 5 |
| `NotificationBellViewComponentTest` | Antall uleste varsler i menyen | 2 |
| **Totalt** | | **188** |

Antallet er antall testmetoder. `[Theory]`-tester kjøres med flere verdier, så antall kjøringer er høyere.

### Resultater

| Kjøring | Resultat |
|---|---|
| Siste kjøring på `main` | **(fyll inn: antall bestått / totalt)** |
| Kodedekning | **(fyll inn fra CI-kommentaren på PR-en)** |

## Brukervennlighetstesting

**(Fyll inn: hvem som testet, når og hvordan, for eksempel tilbakemelding fra læringsassistent, medstudenter eller tenk-høyt-tester.)**

| # | Tilbakemelding | Endring vi gjorde | Status |
|---|---|---|---|
| 1 | Mye tomrom på oversiktssidene | Kart og liste ved siden av hverandre, kartet står fast når man blar | Løst |
| 2 | Kart og oversikt var to sider | Slått sammen til én side med «Trenger handling» og filtre | Løst |
| 3 | Felt ble ikke validert mens man skrev | Validering mens man fyller ut skjemaene | Løst |
| 4 | Vanskelig å se hvor man har plassert et behov eller en ressurs | Markør i kartet der man klikker eller søker | Løst |
| 5 | Ingen bekreftelse ved utlogging | Bekreftelsesdialog før utlogging | Løst |
| 6 | **(fyll inn)** | | |

## Sikkerhetstesting

| # | Scenario | Forventet | Testet med | Resultat |
|---|---|---|---|---|
| 1 | 10 feil passord på rad | Kontoen låses | Enhetstest + manuelt | **(fyll inn)** |
| 2 | Ressursleverandør åpner `/Need/Overview` | Tilgang nektet | Manuelt | **(fyll inn)** |
| 3 | Ressursleverandør prøver å redigere en annens ressurs (endrer ID i URL) | Nektes | Enhetstest + manuelt | **(fyll inn)** |
| 4 | Koordinator åpner `/Account/CreateUser` | Tilgang nektet | Enhetstest + manuelt | **(fyll inn)** |
| 5 | Innlogging med `returnUrl` til et annet nettsted | Blir på vårt nettsted | Enhetstest | **(fyll inn)** |
| 6 | POST uten antiforgery-token | Avvises (400) | Manuelt | **(fyll inn)** |
| 7 | `<script>alert(1)</script>` i navn på behov | Vises som tekst, kjøres ikke | Manuelt | **(fyll inn)** |
| 8 | `' OR 1=1 --` i søk og skjemaer | Behandles som vanlig tekst | Manuelt | **(fyll inn)** |
| 9 | `appbruker` prøver `CREATE TABLE` i databasen | `command denied` | Manuelt i containeren | **(fyll inn)** |
| 10 | Sikkerhetsheadere på svar | CSP, `X-Frame-Options` osv. er satt | Enhetstest + nettleserens utviklerverktøy | **(fyll inn)** |

## Manuelle funksjonstester

| # | Scenario | Forventet | Resultat |
|---|---|---|---|
| 1 | Start via AppHost på en ren maskin | Alle tjenester blir grønne, appen svarer på port 5027 | **(fyll inn)** |
| 2 | Registrere ny ressursleverandør | Brukeren opprettes og kan logge inn | **(fyll inn)** |
| 3 | Admin oppretter en koordinator | Koordinatoren kan logge inn og ser Oversikt | **(fyll inn)** |
| 4 | Glemt passord | Lenke i loggen, nytt passord virker | **(fyll inn)** |
| 5 | Behov og ressurs med tomme eller ugyldige felt | Feilmelding, ingen krasj | **(fyll inn)** |
| 6 | Registrere behov med tegnet område | Området og arealet vises i kartet | **(fyll inn)** |
| 7 | Matche og tildele en ressurs | Ressursen vises som tildelt, eieren får varsel | **(fyll inn)** |
| 8 | Endre status fra Ny direkte til Løst | Avvises med feilmelding | **(fyll inn)** |
| 9 | Markere behov som løst | Ressursene leveres tilbake, eieren får varsel | **(fyll inn)** |
| 10 | Eksport til CSV og GeoJSON | Filen lastes ned, æøå er riktige | **(fyll inn)** |
| 11 | Ukjent adresse | 404-siden vises | **(fyll inn)** |
| 12 | Stopp og start Aspire | Dataene er fortsatt der | **(fyll inn)** |
