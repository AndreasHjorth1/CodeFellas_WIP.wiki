# Brukere og funksjonalitet

## Brukere og roller

Appen har tre typer brukere.

| Rolle | Hvem | Hvordan brukeren opprettes |
|---|---|---|
| Administrator (`Admin`) | Offentlig aktør med fullt ansvar | Av en annen administrator, via **Opprett bruker** |
| Koordinator (`Coordinator`) | Kriseledelsen, som matcher ressurser mot behov | Av en administrator, via **Opprett bruker** |
| Ressursleverandør (ingen rolle) | Privatpersoner, bedrifter og frivillige | Registrerer seg selv via **Registrer** på forsiden |

### Forhåndsdefinerte brukere

Ved lokal kjøring opprettes én testbruker for hver rolle:

| Brukernavn | Passord | Rolle |
|---|---|---|
| `admin@beredt.local` | `Demo2026!` | Administrator |
| `koordinator@beredt.local` | `Demo2026!` | Koordinator |
| `user@beredt.local` | `Demo2026!` | Ressursleverandør |

### Tilgang per rolle

| | Administrator | Koordinator | Ressursleverandør | Ikke innlogget |
|---|---|---|---|---|
| Forside, kriseinformasjon, personvern, om oss | ✓ | ✓ | ✓ | ✓ |
| Registrere seg og logge inn | | | | ✓ |
| Oversikt med kart over behov og ressurser | ✓ | ✓ | – | – |
| Registrere, endre og slette behov | ✓ | ✓ | – | – |
| Matche og tildele ressurser til behov | ✓ | ✓ | – | – |
| Registrere egne ressurser | ✓ | ✓ | ✓ | – |
| Se og endre ressurser | Alle | Alle | Egne | – |
| Varsler om egne ressurser | ✓ | ✓ | ✓ | – |
| Logg over endringer | ✓ | ✓ | – | – |
| Eksport til CSV og GeoJSON | ✓ | ✓ | – | – |
| Opprette brukere med rolle | ✓ | – | – | – |
| Min profil (endre telefonnummer) | ✓ | ✓ | ✓ | – |

## Funksjonalitet

### Behov
- Registrere et behov med navn, beskrivelse, kategori, viktighet (akutt eller planlagt), frist og telefonnummer.
- Plassere behovet med et klikk i kartet, eller tegne et område.
- Følge behovet gjennom statusene Ny → Vurderes → Tildelt → Løst. Status kan bare flyttes ett steg om gangen.
- Når et behov er løst eller slettet, frigjøres de tildelte ressursene automatisk.

### Ressurser
- Registrere en ressurs med kategori, antall, tidsrom den er tilgjengelig og posisjon i kartet.
- Kategoriene er provisjon, klær, verktøy, kjøretøy, materialer, kompetanse og annet.
- Ressursleverandører ser og endrer bare sine egne ressurser.

### Matching og tildeling
- På et behov viser **Match** tilgjengelige ressurser i riktige kategorier, med den nærmeste først.
- Kjøreruten fra ressursen til behovet vises i kartet.
- Koordinatoren velger hvor mange av en ressurs som skal tildeles. Ledig antall oppdateres automatisk.

### Varsler
Eieren av en ressurs får varsel (bjellen i menyen) når ressursen:
- blir tildelt et behov
- blir levert tilbake fordi tildelingen fjernes
- blir levert tilbake fordi behovet er løst eller slettet

### Oversikt og kart
- Kart over behov og ressurser, med filtre for type, viktighet og status.
- Listen **Trenger handling** viser behov som ikke har fått ressurser.
- Bakgrunnskart: topografisk (standard), OpenStreetMap og satellitt.

### Logg
- Viser hvem som opprettet, endret status på eller slettet et behov, og når.
- Kan filtreres på type hendelse og tidsrom, og man kan søke på navn, e-post og behov.

### Eksport
- Behov og ressurser kan lastes ned som CSV (for regneark) eller GeoJSON (for kartverktøy).

### Kriseinformasjon
- Offentlig side med råd ved kriser og kart over tilfluktsrom fra DSB.

## Navigering i applikasjonen

### Ikke innlogget
Forsiden viser hva løsningen er og hvordan man kan bidra. Menyen har **Kriseinformasjon**, **Logg inn** og **Registrer**.

### Ressursleverandør
Etter innlogging kommer man til **Mine ressurser**.

```text
Mine ressurser ──▶ Registrer ressurs ──▶ (klikk i kartet, fyll ut skjema) ──▶ Mine ressurser
      │
      └──▶ Rediger / slett ressurs
Bjellen ──▶ Varsler        Profilmenyen ──▶ Min profil / Logg ut
```

### Administrator og koordinator
Etter innlogging kommer man til **Oversikt**. Menyen har **Oversikt**, **Behov**, **Ressurser**, **Mine ressurser** og **Logg**. Administratoren har i tillegg **Opprett bruker**.

Typisk arbeidsflyt for et behov:

```text
Behov ──▶ Registrer behov ──▶ Behovet vises på Oversikt under «Trenger handling»
                                        │
                                        ▼
                         Match ──▶ Tildel ressurs (status: Tildelt)
                                        │
                                        ▼
                               Marker som løst (status: Løst,
                               ressursene leveres tilbake)
```
