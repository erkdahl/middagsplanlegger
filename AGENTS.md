# Middagsplanlegger

Dette prosjektet er en personlig middagsplanlegger. Målet er å bygge opp en gjenbrukbar base med go-to middager som kan brukes til å lage ukesplaner som passer familiens timeplan.

## Hovedmål

- Holde en ryddig middagsbase med retter som faktisk brukes ofte.
- Gjøre det lett å velge middag basert på tid, energi, hverdag/helg og familiens schedule.
- Etter hvert støtte ingredienser og handleliste, men først prioritere gode middagsvalg.
- Bevare enkelhet: data skal være lett å lese og redigere manuelt.

## Foreslått arbeidsflyt

1. Legg nye retter i `middager/base.yml`.
2. Bruk feltene som finnes, men fyll bare inn det som er kjent.
3. Når en uke skal planlegges, bruk `planer/` for konkrete ukesplaner.
4. Bruk `maler/ukesplan.md` som utgangspunkt for nye planer.
5. Når ingredienser blir viktige, utvid rettene i `middager/base.yml` før det bygges egen handleliste-logikk.

## Viktige prinsipper

- Ikke overkompliser datamodellen tidlig.
- Prioriter middager som er realistiske på vanlige hverdager.
- Skill mellom aktiv tid og total tid når det er nyttig.
- Merk retter med praktiske tags, for eksempel `rask`, `barnevennlig`, `rester`, `fisk`, `vegetar`, `helg`, `travelt`.
- Bruk norske navn og beskrivelser.
- Ikke slett eller omskriv eksisterende middagsdata uten å bevare informasjonen.

## Filer og mapper

- `README.md`: Kort introduksjon til prosjektet og strukturen.
- `middager/base.yml`: Den viktigste databasen med middager.
- `middager/README.md`: Forklaring av feltene i middagsbasen.
- `planer/`: Konkrete ukeplaner, en fil per uke eller periode.
- `maler/`: Maler for nye middager og ukesplaner.

## Middagsdata

Foretrukket format for nå er YAML. Det er lesbart, lett å diff'e i Git og enkelt å parse senere hvis dette blir en app eller et script.

Hver middag bør ha:

- `id`: Stabil, kort id med små bokstaver og bindestrek.
- `navn`: Navnet på retten.
- `tid_min`: Cirka total tid i minutter.
- `aktiv_tid_min`: Cirka aktiv arbeidstid hvis kjent.
- `kategori`: For eksempel `hverdag`, `helg`, `restemat`, `gjester`.
- `tags`: Praktiske merkelapper.
- `passer_nar`: Kort tekst om når retten passer.
- `notater`: Små praktiske erfaringer.
- `ingredienser`: Kan være tom i starten.

## Når AI lager middagsplan

Når du blir bedt om å lage middagsplan:

1. Les først `middager/base.yml`.
2. Spør etter eller bruk oppgitt schedule for uken.
3. Match travle dager med raske/lav-innsats retter.
4. Varier proteiner, kjøkken/stil og tyngde gjennom uken.
5. Foreslå rester der det er naturlig.
6. Ikke introduser helt nye middager med mindre brukeren ber om det eller basen er for tynn.
7. Skriv planen konkret med dag, middag, estimert tid og kort begrunnelse.

## Fremtidige utvidelser

Mulige neste steg:

- Ingredienser per rett.
- Automatisk handleliste.
- Preferanser per person.
- Sesong, budsjett og sunnhetsnivå.
- Kobling mellom kalender/schedule og middagstyper.
- Rating etter gjennomført middag.
