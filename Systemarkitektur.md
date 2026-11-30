# Systemarkitektur

Appen er laget i ASP.NET Core MVC (.NET 10) med Entity Framework Core og MariaDB. Webappen og databasen kjører i Docker-containere, og startes og kobles sammen av .NET Aspire.

## Oversikt

```text
                       ┌──────────────────── Docker ────────────────────┐
Nettleser ──HTTP──▶    │  Prosjekt (webapp)  ──appbruker──▶  MariaDB    │
(Leaflet-kart)         │  port 5027 → 8080                  (Mapdb)     │
                       └────────────────────────────────────────────────┘
                                    ▲
                       Prosjekt.AppHost (Aspire) starter begge, setter
                       tilkoblingsstrenger og venter på databasen
```

## Prosjekter i løsningen

| Prosjekt | Ansvar |
|---|---|
| `Prosjekt` | Selve webappen: kontrollere, views, modeller, datatilgang og tjenester |
| `Prosjekt.AppHost` | Aspire-orkestrering. Starter MariaDB-containeren og appen (bygget fra `Prosjekt/Dockerfile`), oppretter databasebrukeren `appbruker` og sender inn tilkoblingsstrengene |
| `Prosjekt.ServiceDefaults` | Felles Aspire-oppsett: helsesjekker, logging og telemetri |
| `Prosjekt.Xunit.Test` | Enhetstester (xUnit v3) |

## Lagdeling

```text
Nettleser ──▶ Controller ──▶ Repository (interface) ──▶ ApplicationDbContext (EF Core) ──▶ MariaDB
                  │
                  └──▶ View (Razor) + JavaScript (Leaflet)
```

- **Kontrollere** tar imot forespørsler, validerer input og sjekker tilgang. De snakker ikke direkte med databasen.
- **Repositorier** (`INeedRepository`, `IResourceRepository`, `IAllocationRepository`, `INotificationRepository`, `IUserRepository`) skjuler EF Core bak et interface. Kontrollerne får dem via dependency injection, og testene bytter dem ut med falske implementasjoner.
- **ViewModels** skiller det skjemaene viser fra det som lagres i databasen.
- **Enums** (`Models/Enums`) beskriver kategorier, viktighet og status, og lagres som tekst i databasen.

## Kontrollere

| Kontroller | Tilgang | Ansvar |
|---|---|---|
| `HomeController` | Åpen. `Index` (oversikt) krever innlogging | Forside, oversikt med kart, kriseinformasjon, personvern, om oss, 404-side og feilside |
| `AccountController` | Åpen. `CreateUser` bare for Admin | Registrering, innlogging, utlogging, glemt og tilbakestilling av passord, opprette brukere med rolle |
| `NeedController` | Admin og koordinator | Opprette, redigere og slette behov. Matche og tildele ressurser, markere behov som løst |
| `ResourceController` | Innloggede brukere | Registrere, redigere og slette ressurser. Vanlige brukere ser bare egne ressurser |
| `ExportController` | Admin og koordinator | Eksport av behov og ressurser til CSV og GeoJSON |
| `AuditLogController` | Admin og koordinator | Logg over endringer på behov |
| `NotificationController` | Innloggede brukere | Varsler til ressurseiere |
| `ProfileController` | Innloggede brukere | Min profil, endre telefonnummer |

## Datamodell

| Tabell | Innhold |
|---|---|
| `Needs` | Behov: navn, beskrivelse, kategori, telefon, viktighet (akutt/planlagt), frist, status, koordinater og eventuelt tegnet område (GeoJSON med areal) |
| `Resources` | Ressurser: navn, beskrivelse, kategori, antall, tilgjengelighet, tidsrom, koordinater og eier (`UserId`) |
| `Allocations` | Kobler et behov til en ressurs med et antall. Ledig antall regnes ut, det lagres ikke |
| `Notifications` | Varsler til eieren av en ressurs, med lest/ulest |
| `AuditLogs` | Hvem som opprettet, endret eller slettet et behov, og når |
| `AspNet*` | ASP.NET Core Identity: brukere, roller og innloggingsdata |

Koordinater lagres som `Coordinates` (WGS84 / EPSG:4326) i kolonnene `Latitude` og `Longitude`.

## Sentral logikk

| Hva | Hvor | Forklaring |
|---|---|---|
| Statusflyt | `EntryStatusFlow` | Ny → Vurderes → Tildelt → Løst. Bare ett steg om gangen, fremover eller tilbake. Sjekkes på serveren |
| Matching | `CategoryMatching` | Oversetter behovstype til aktuelle ressurskategorier, for eksempel Snørydding → Kjøretøy og Verktøy |
| Avstand | `Distance` | Haversine-formelen. Ressursene sorteres med den nærmeste først |
| Tidssone | `NorwegianTime` | Gir norsk tid, uavhengig av om serveren kjører Windows eller Linux |
| Eksport | `Csv`, `GeoJson` | Lager CSV- og GeoJSON-filer |
| Logg | `AuditLogService` | Lagrer endringer på behov i `AuditLogs` |

## Eksterne tjenester

| Tjeneste | Brukes til |
|---|---|
| Kartverket (cache.kartverket.no) | Topografisk bakgrunnskart (standard) |
| OpenStreetMap | Alternativt bakgrunnskart |
| Esri World Imagery | Satellittbilder |
| Nominatim (OpenStreetMap) | Stedssøk og adresse fra koordinater |
| Valhalla (OpenStreetMap) | Kjørerute og kjøreavstand ved matching |
| DSB (ogc.dsb.no) | Tilfluktsrom på siden for kriseinformasjon |
| cdnjs | Leaflet, Leaflet.draw og Font Awesome |

## Kjente begrensninger

- Appen sender ikke ekte e-post. Lenker for tilbakestilling av passord skrives til loggen.
- Ingen tofaktorautentisering. Etter avtale med foreleser inngår det ikke i faget.
- MariaDB-imaget er `latest` og bør låses til en versjon.
