<p align="center"><img src="bilder/ikon.png" width="120" alt="Økoled-ikonet: et hvitt nullpunktdiagram på blå bakgrunn"></p>

<h1 align="center">Økoled</h1>

<p align="center">KRV-analyse, markedstilpasning og prisberegning for faget Økonomi og ledelse.<br>For Mac og Windows.</p>

<p align="center"><a href="https://github.com/BTho008/okoled/releases/latest"><b>Last ned siste versjon</b></a></p>

---

Økoled erstatter de vanlige Excel-malene. Du fyller inn tallene fra oppgaven, og appen regner ut svarene og tegner grafene. Alle knappene ligger i båndet øverst, slik som i Excel. Med **Kopier bilde** på hvert kort limer du tabeller og grafer rett inn i Word.

![KRV-analyse med nøkkeltall og nullpunktdiagram](bilder/krv.png)

## Hva appen kan

**KRV-analyse**
- Dekningsbidrag, dekningsgrad, nullpunkt i kroner og enheter, og sikkerhetsmargin
- Følsomhetsanalyse med kritiske verdier
- Nullpunktdiagram med sikkerhetsmargin tegnet inn

**Markedstilpasning**
- Tabeller for pris og kostnader per enhet og totalt, med DEI og DEK mellom radene
- Enhetsdiagram og totaldiagram med nedre og øvre nullpunkt og optimal mengde (DEI = DEK)
- Prisdifferensiering og tilleggsordre i et marked 2
- Simulering av endringer i pris og kostnader, vist med stiplede linjer
- Priselastisitet

![Markedstilpasning med enhetsdiagram](bilder/marked.png)

**Prisberegning**
- Selvkostmetoden, bidragsmetoden, avansemetoden og påslagsmetoden
- Kalkyle med timepris og tilleggskalkyle, med ferdig regning til kunden
- «Vis utregning» viser hvordan hvert tall er regnet ut

![Prisberegning med selvkostmetoden](bilder/pris.png)

**Tegn i diagram**
- Sett inn tekst, piler, linjer, klammer, ringer, bokser, punkter og fargede områder i diagrammene
- Avlesning: klikk på et punkt og få stiplede linjer til aksene med verdiene
- Figurene fester seg til punkter og kryss på linjene, for eksempel nullpunktet
- Endre aksetitlene, eller skjul appens egne merknader og tegn alt selv
- Angre, gjør om, dupliser, kopier og lim inn
- Tegningene lagres i oppgavefilen og kommer med når du kopierer diagrammet som bilde

![Tegn i diagram med tekst, pil, avlesning og farget område](bilder/tegn.png)

**Regn i feltene**
- Skriv en formel som i Excel, for eksempel `=2+2` eller `=(400+50)*1,2`, i alle tallfelt
- Svaret vises mens du skriver, og feltet husker formelen så du kan endre den senere
- Bruk `+ - * / ^`, parenteser og prosent (`=2000*25%`)

**Lagring**
- Hver oppgave lagres som en `.okoled`-fil som du kan åpne igjen senere
- Hurtigtaster: ⌘S / Ctrl+S lagrer, ⌘O / Ctrl+O åpner og ⌘N / Ctrl+N lager en ny oppgave

## Installere

Last ned riktig fil fra [Releases](https://github.com/BTho008/okoled/releases/latest):

| Plattform | Arkitektur | Fil |
|---|---|---|
| macOS | Apple Silicon (ARM64) | `Okoled-…-arm64.dmg` |
| macOS | Intel (x64) | `Okoled-…-x64.dmg` |
| Windows | Installasjonsprogram (x64) | `Okoled-Setup-….exe` |
| Windows | Portabel versjon (x64) | `Okoled-Portable-….exe` |

Appen er ikke signert med et betalt utviklersertifikat, så systemet advarer første gang du åpner den:

- **Mac:** Åpne `.dmg`-filen og dra Økoled til Programmer. Første gang høyreklikker du appen og velger **Åpne**, og så **Åpne** igjen. Hvis det ikke går, åpner du **Systeminnstillinger → Personvern og sikkerhet** og trykker **Åpne likevel**.
- **Windows:** Hvis SmartScreen vises, trykker du **Mer informasjon** og så **Kjør likevel**.

## Oppdateringer

Fra versjon 1.3.0 oppdaterer Økoled seg selv. Appen virker helt uten internett. Den spør bare GitHub om det finnes en ny versjon når den starter, og laster den ned når du ber om det. Du finner også **Se etter oppdateringer** nederst i sidefeltet.

Har du en eldre versjon, må du laste ned 1.3.0 selv én gang.

## Lisens

Økoled er gratis å laste ned og bruke til ikke-kommersielle formål, for eksempel skolearbeid og egne studier.

Du har **ikke** lov til å
- selge appen eller ta betalt for den,
- dele eller laste opp appen andre steder (del heller en lenke til denne siden),
- endre appen eller lage nye versjoner basert på den.

Den fullstendige lisensen er [PolyForm Strict 1.0.0](LICENSE.md).
