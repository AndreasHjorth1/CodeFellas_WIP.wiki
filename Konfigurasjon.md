# Konfigurasjon og miljøvariabler

Trinnvis installasjon står i [README](../blob/main/README.md). Her er en oversikt over hva appen trenger av konfigurasjon, og hvor det kommer fra.

## Hemmeligheter (user-secrets)

Hemmelighetene settes én gang per maskin med `dotnet user-secrets` på `Prosjekt.AppHost`. De lagres utenfor repoet, så de kommer aldri med i git.

| Nøkkel | Påkrevd | Brukes til |
|---|---|---|
| `Parameters:db-app-passord` | Ja | Passordet til databasebrukeren `appbruker` |
| `Parameters:https-passord` | Nei | Passordet til HTTPS-sertifikatet, bare hvis du bruker HTTPS |

```
dotnet user-secrets set "Parameters:db-app-passord" "<passord>" --project Prosjekt/Prosjekt.AppHost
```

Root-passordet til MariaDB lages automatisk av Aspire.

## Tilkoblingsstrenger

Aspire sender disse inn til appen som miljøvariabler. Appen stopper med en feilmelding hvis en av dem mangler.

| Navn | Databasebruker | Brukes til |
|---|---|---|
| `ConnectionStrings__MapdbApp` | `appbruker` | Alt vanlig arbeid i appen. Kan bare lese, legge til, endre og slette rader |
| `ConnectionStrings__Mapdb` | `root` | Bare migreringer ved oppstart, fordi de trenger å lage og endre tabeller |

## Andre miljøvariabler

| Navn | Satt av | Betydning |
|---|---|---|
| `SeedDemoData` | AppHost (`true`) | Oppretter testbrukere og eksempeldata ved oppstart |
| `ASPNETCORE_HTTPS_PORTS`, `Kestrel__Certificates__Default__*` | AppHost | Settes bare når HTTPS-sertifikatet finnes |

## Porter

| Tjeneste | Adresse |
|---|---|
| Webappen | http://localhost:5027 |
| Webappen med HTTPS | https://localhost:5028 |
| MariaDB | Porten velges av Aspire og vises i dashboardet |
| Aspire-dashboardet | Åpnes automatisk ved oppstart |

## Ved oppstart

1. AppHost starter MariaDB og venter til den er klar.
2. AppHost lager databasen `Mapdb` og brukeren `appbruker`, hvis de ikke finnes.
3. Webappen kjører migreringene som `root`.
4. Webappen oppretter rollene `Admin` og `Coordinator`.
5. Med `SeedDemoData` opprettes testbrukerne og eksempeldata.

## Docker

Webappen bygges fra `Prosjekt/Prosjekt/Dockerfile` i flere steg, og kjører som en vanlig bruker uten root-tilgang. Databasen lagres i et Docker-volum, så dataene overlever omstart.

## Tilgang til databasen

Databasen kjører i en container som heter `mariadbcontainer-` og noen tilfeldige bokstaver. Appen må være startet.

### Via Docker Desktop (enklest)
1. Åpne Docker Desktop og gå til **Containers**.
2. Klikk på containeren som starter med `mariadbcontainer`.
3. Velg fanen **Exec**.
4. Skriv inn denne kommandoen og trykk Enter:
   ```
   mariadb -uroot -p"$MYSQL_ROOT_PASSWORD" Mapdb
   ```

### Via PowerShell
Finn navnet på containeren:
```
docker ps --filter "name=mariadbcontainer" --format "{{.Names}}"
```
Logg inn som root (bytt ut `<navn>` med navnet over):
```
docker exec -it <navn> sh -c 'mariadb -uroot -p"$MYSQL_ROOT_PASSWORD" Mapdb'
```
Eller logg inn som appens egen bruker, med passordet du valgte i `db-app-passord`:
```
docker exec -it <navn> mariadb -u appbruker -p Mapdb
```

`$MYSQL_ROOT_PASSWORD` er root-passordet som Aspire har laget. Det ligger inne i containeren, så du trenger ikke vite det selv.

### Nyttige kommandoer
```sql
SHOW TABLES;
SELECT Email FROM AspNetUsers;
SELECT Name, Status FROM Needs;
SHOW GRANTS FOR 'appbruker'@'%';
```
Skriv `exit` for å gå ut.

## Database og migreringer

Ny migrering (fra mappen `Prosjekt`):
```
dotnet ef migrations add <Navn> --project Prosjekt
```
Den kjøres automatisk ved neste oppstart.

## Logger og helse

- Logger, status og sporing for alle tjenester vises i Aspire-dashboardet.
- I Development svarer webappen på `/health` og `/alive`.

## Kontinuerlig integrasjon

`.github/workflows/build-test.yml` kjører på hver pull request og push mot `main`. Den bygger løsningen, kjører testene med kodedekning og legger resultatet som kommentar på pull requesten.
